# Packet-filter schemas 01 and 02, version 01

Schema `01` defines packet-filter rules. Schema `02` accepts those same
rules and adds spam mode and threshold controls. These schema definitions
apply to the rule bytes inside a NOC target block.

## Revisions, renewal and clears

A revision is a strictly increasing, nonzero value for each publisher. A
publisher can use UTC Unix seconds as long as it keeps values increasing.
All parts of a revision carry the same value. A newer revision updates the records it carries.
The repeater keeps existing records that it does not receive again until
their original deadlines. A publisher can therefore send its full desired
set at each refresh, and a repeater that misses a part keeps the previous
lease for the rules in that part.

A filter rule is identified at the receiver by the publisher's full public
key, schema ID and rule ID. An assertion with the same identity adds or
replaces the rule and renews its lease. A clear removes that rule immediately.
Each accepted assertion starts a one-hour lease from receipt in the
reference firmware. Expiry is measured with repeater uptime, so the
repeater can accept updates with an unset wall clock.

Matching blocks in each part are checked as one transaction. A malformed
rule or insufficient capacity rejects the matching updates in that part.
Parts can apply independently in any arrival order within a revision. The
reference receiver rejects older revisions and duplicate part indexes.
It saves the newest accepted revision per publisher before applying rules.
A reboot clears active rules and the part bitmap. The next update must
have a higher revision than the saved checkpoint. Before the first
checkpoint, a previously signed part may still be accepted.

## Capacity and local policy

The NOC transport sets no rule-table size. In the reference firmware, local
rules have their own table, with 32 slots in the default build. NOC uses a
separate RAM table with eight slots in the schema-01-only firmware and 16
shared slots in the firmware supporting both schemas. Any enrolled publisher
can use available feed slots. Local rules are evaluated first. Spam mode and
threshold use separate per-publisher leases.

## Filter records

All values in the encoding column are hexadecimal.

| Record | Encoding | Action |
| --- | --- | --- |
| Flood requests | `12` | Drop forwarded flood requests and anonymous requests |
| Flood adverts | `13` | Drop forwarded flooded adverts |
| Extended group text rule | `E0 <length> <id> <fields...>` | Drop eligible group text matching a channel selector and any supplied predicates |
| Clear a rule | `E2 01 <id>` | Clear the sending publisher's rule with that ID in this schema |
| Flood packet rule | `E3 <length> <id> <fields...>` | Drop eligible flooded packets matching the supplied type mask and optional predicates |

The fixed profiles use their opcode as their rule ID. An extended rule ID
can be `01` through `DF` except `12` and `13`. The length in `E0` and `E3`
counts all bytes after the length byte, including the rule ID. Each field
is encoded as `<tag> <length> <value>`. A tag can appear once per rule.
Each rule ID can appear once across the matching target blocks of a part.
An unsupported or malformed field rejects the matching part.

| Tag | Records | Value |
| --- | --- | --- |
| `01` | E0 | One or more distinct channel aliases from the table below |
| `02` | E0 | Pattern matched against the displayed sender name |
| `03` | E0 | Pattern matched against the message text |
| `04` | E0, E3 | Nonzero throttle interval in seconds, as an unsigned little-endian 16-bit value |
| `05` | E0, E3 | Inclusive minimum and maximum hop counts as two bytes. Bounds are 0 through 64. Maximum `FF` means unbounded |
| `06` | E0, E3 | One raw on-air channel-tag byte. Requires local opt-in |
| `07` | E0 | One exact local filter channel name, UTF-8 without a terminator, 1 to 15 bytes in the reference build |
| `08` | E3 | Nonzero 16-bit payload-type mask, little-endian. Bit n selects raw payload type n |
| `09` | E3 | One full 32-byte verified advert-origin public key |
| `0A` | E3 | Empty value. Give each verified advert origin its own throttle budget |
| `0B` | E0, E3 | Prefix of the first relay in a flooded path, 1 to 3 bytes in on-air order |

The entry-relay field `0B` requires at least one recorded hop and a path
hash at least as wide as the prefix. It is combined with the rule's other
predicates. It matches the reported route, which does not authenticate the
relay. Older receivers reject a part if a target block that matches them
contains this field. Send such rules in separate parts when publishing to a
mixed fleet.

### Group text

E0 requires exactly one channel selector from tags `01`, `06` and `07`.
Alias- and name-based rules also require a sender pattern, text pattern,
throttle, hop range or entry relay. Names and aliases match through the locally
configured channel key. An unconfigured name or alias matches no traffic.
Sender patterns match the displayed name and do not authenticate the
message author.

For everyone, rule `36` drops Public group text whose first relay starts
with `08 7F`. The complete target block is `00 0A E0 08 36 01 01 01 0B 02 08 7F`.

Tag `06` can match flooded group text without a channel key. When combined
with a sender or text pattern, the receiver still needs to decrypt the
packet before it can evaluate that pattern. All channels sharing the same
on-air tag can match. Enable hash-based feed rules with `noc chanhash on`
on the USB serial console. With opt-in off, a matching part carrying a
channel-tag rule is rejected and existing channel-tag rules are inactive.

### Flood packets

E3 requires tag `08` and matches only flood routes. For example, `81 00`
selects ordinary and anonymous requests, `10 00` selects adverts,
`04 00` selects `TXT_MSG`, and `00 03` selects path and trace. Bits
12–14 can select raw types that the local firmware does not classify.
A rule only acts on packets the firmware makes available for forwarding.
The relay cannot distinguish room-server and companion traffic from the
`TXT_MSG` type alone.

The channel-tag predicate `06` can be used in E3 only with a mask confined
to group text, Group Data, or both. An advert-origin predicate `09` requires
an advert-only mask. The repeater matches the full key after its ordinary
advert signature verification. This does not identify the origin of a
transit request or direct message.

A throttle admits the first matching packet and suppresses excess matches
during the interval. The default budget is shared by all matches for that
rule. An E3 advert-only rule with `0A 00` and tag `04` instead uses a
budget per verified origin. Tag `09` and `0A` are mutually exclusive.
The reference firmware shares 16 live origin budgets across the feed
rules. When that table is full, new origin budgets wait for an entry to
expire. Renewal of an identical active rule keeps its current budget.
Subsequent filter and routing checks still apply to admitted packets.

A fresh NOC packet with a valid signature from an enrolled publisher is
exempt from feed drop rules. Local rules and stock forwarding checks
still apply.

## Channel aliases

| Alias | Local filter channel name |
| --- | --- |
| `01` | `Public` |
| `02` | `#test` |
| `03` | `#wardriving` |
| `04` | `#ping` |
| `05` | `#bot` |
| `06` | `#testing` |
| `07` | `#weather` |

An alias selects the channel with this exact name in the repeater's local
filter channel configuration. `Public` is the built-in MeshCore channel.
A separately configured `#public` hashtag does not match alias `01`.
Install the corresponding channel key before
using content filtering, for example with `filter chan add #test` in the
reference firmware. A rule matches a channel only when the message was
successfully decrypted with that configured key. An unconfigured alias
matches no traffic. An unknown alias byte makes the rule invalid. The
`#noc` feed channel is configured separately.

## Schema 02 spam controls

`E1 02 <mode> <threshold>` is four bytes. A part can contain one such record
across its matching blocks. Mode `01` selects shadow scoring and `02` selects
drop. A threshold from `01` through `64` is decimal 1 through 100. In either
field, `00` clears the publisher's setting immediately and `FF` leaves that
field and its deadline alone. An assertion renews only the fields it carries.
The two fields use independent one-hour leases.

A repeater must opt in locally to accept a part containing this record.
The feed can strengthen the effective spam policy. It does not rewrite or
weaken the operator's saved configuration. Model weights and synchronization
are outside this record.

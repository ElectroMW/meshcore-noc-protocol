# Packet-filter schemas 01 and 02, versions 01 and 02

Schema `01` defines packet-filter rules. Schema `02` accepts those same
rules and adds spam mode and threshold controls. These schema definitions
apply to the rule bytes inside a NOC target block.

Schema version `02` adds fields `15` through `18`. Use version `02`
when publishing any of those fields. The schema IDs and NOC packet framing
stay the same.

## Schema compatibility

The schema ID is the compatibility boundary. Versions `01` through `FF`
are valid for these schemas, and version `00` is reserved. A receiver
accepts any nonzero version of a schema ID it implements. A newer schema
version may add length-delimited fields or records while preserving the
framing, validation rules and meaning of existing fields and records.
Use a new schema ID for incompatible changes.

Send a single part at the schema version it uses. Older compatible
receivers apply the rules they understand, skip a whole rule with an
unsupported field and skip future records in the reserved `E4`–`EF`
range by length. A rule that depends on a new condition must carry that
condition in its own record. Do not put a restriction in a separate
extension record and assume an older receiver will enforce it. Retain
any required fallback as a separate rule and check how it combines with
the newer rule on receivers that apply both.

The schema version does not change rule identity or replay tracking.
A newer version can renew or clear a rule from an earlier version of
the same schema, subject to the usual revision checks below. Firmware
with the earlier exact-version check requires one update before it can
ingest versions beyond `01`.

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
Each accepted filter assertion starts a lease from receipt. The default
is one hour. The lease field can set it to 15 minutes through 24 hours.
Expiry uses repeater uptime, so an unset wall clock is fine.

One exception applies to self-renewing rules (field `18`, schema version `02`).
When an assertion repeats an active rule with the same identity and the same
rule body, including the same renewal and maximum values, the lease becomes the
later of the rule's current expiry and the lease the assertion would start,
capped at the rule's renewal deadline. Order and lease values are not part of
that comparison. Any other change to the rule restarts the lease from receipt.
A refresh therefore never shortens a lease that drops have already extended.
Rules without field `18` always restart from receipt.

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
can use available feed slots. An admin rule is evaluated first and its
decision is final. Feed rules are scanned by ascending order, then by
ascending rule ID. Further ties use the publisher key in byte order, then
the schema ID. The default order is `80`, including fixed profiles.

A feed forward only exempts the packet from later feed rules from the same
publisher, including rules in the other schema. Another publisher can still
drop it. The forward leaves the owner's spam scorer, advert limiter,
forwarding pause and routing limits in force. In schema 02, spam mode and
threshold leases require the owner's separate local opt-in.

A fresh NOC packet with a valid signature from an enrolled publisher is
exempt from feed drop rules. Local rules and stock forwarding checks
still apply.

## Filter records

All values in the encoding column are hexadecimal.

| Record | Encoding | Action |
| --- | --- | --- |
| Flood requests | `12` | Drop forwarded flood requests and anonymous requests |
| Flood adverts | `13` | Drop forwarded flooded adverts |
| Extended group text rule | `E0 <length> <id> <fields...>` | Apply the action to eligible group text matching a channel selector and all supplied predicates |
| Clear a rule | `E2 01 <id>` | Clear the sending publisher's rule with that ID in this schema |
| Flood packet rule | `E3 <length> <id> <fields...>` | Apply the action to eligible flooded packets matching the type mask and all supplied predicates |

The fixed profiles use their opcode as their rule ID. An extended rule ID
can be `01` through `DF` except `12` and `13`. The length in `E0` and `E3`
counts all bytes after the length byte, including the rule ID. Each field
is encoded as `<tag> <length> <value>`. A tag can appear once per rule.
Each rule ID can appear once across the matching target blocks of a part.
An unsupported TLV or reserved action skips that rule and removes any
previous version of the same rule from this publisher and schema. The rest
of the part can still apply. A receiver that lacks a field's matcher uses
the same behavior. Invalid lengths, repeated tags and invalid values in
known fields reject the part before applying any updates.

Record types `E4` through `EF` are reserved for records framed as
`<type> <length> <body>`. Receivers skip these records by length. Since
their body is opaque, skipping one does not remove a rule. A record that
extends past its target block rejects the part.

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
| `0C` | E0, E3 | Action byte. `00` drop (default), `01` forward. Other values skip the rule |
| `0D` | E0, E3 | Order byte, lowest first. Default `80` |
| `0E` | E0, E3 | Flood path chain. One flags byte followed by 1–4 adjacent entries, each encoded as a length of 1–3 and that many bytes in on-air order |
| `0F` | E0, E3 | Inclusive minimum and maximum payload lengths, one byte each. Maximum `FF` means unbounded |
| `10` | E0, E3 | Comma-separated canonical region names, 1–31 bytes in UTF-8. Use `unscoped` for an unscoped flood. Unknown names match nothing |
| `11` | E0, E3 | Nonzero path-width mask. Bits 0, 1 and 2 select 1-, 2- and 3-byte hashes. Other bits must be zero |
| `12` | E0 | Exact displayed sender name, 1–31 bytes in UTF-8. Matches case-sensitively after folding look-alike letters, as with `srcname=` |
| `13` | E3 | Node role `01` source, `02` destination or `03` either. Follow with 1–8 node prefixes, each encoded as a length of 1–4 and that many bytes |
| `14` | E0, E3 | Lease byte in 15-minute units, `01`–`60`. Default `04` (one hour) |
| `15` | E0 | Empty value. In shadow only, count otherwise-matching messages from unfamiliar display names |
| `16` | E0 | One mode byte followed by 1–63 literal text bytes. Mode `01` contains and `02` starts with |
| `17` | E0 | One to four exact display names, each preceded by its byte length. Up to 31 bytes total, lengths included |
| `18` | E0, E3 | Two bytes in 15-minute units. Extension after a drop, then maximum lifetime from receipt of the signed assertion |

The entry-relay field `0B` requires at least one recorded hop and a path
hash at least as wide as the prefix. It is combined with the rule's other
predicates. It matches the reported route, which does not authenticate the
relay. For `0E`, flag bit 0 anchors the chain to the first entry and bit 1
anchors it to the last. With neither flag, the chain may occur anywhere.
All other flag bits must be zero. The path hash must cover the longest
entry. Use at most one of `0B` and `0E`. If `11` is also present, the
allowed widths must overlap the widths required by the path predicate.

Builds from before the independent-rule skip change reject matching parts
that contain a field they do not implement. Send newer fields in separate
parts if those builds are still subscribed.

### Group text

E0 requires exactly one channel selector from tags `01`, `06` and `07`.
Alias- and name-based rules also require a sender or text pattern,
throttle, hop range, entry relay, path chain, payload length, region,
path width, exact sender name, literal text, exact-name list or shadow
unfamiliar-name condition. Tags `02`, `12` and `17` are mutually exclusive.
Tags `03` and `16` are mutually exclusive.
Names and aliases match through the locally configured channel key. An unconfigured name or alias matches no traffic.
Sender patterns match the displayed name and do not authenticate the
message author.

For everyone, rule `36` drops Public group text whose first relay starts
with `08 7F`. The complete target block is `00 0A E0 08 36 01 01 01 0B 02 08 7F`.

Tag `06` can match flooded group text without a channel key. When combined
with a sender or text pattern, the receiver still needs to decrypt the
packet before it can evaluate that pattern. All channels sharing the same
on-air tag can match. Enable hash-based feed rules with `noc chanhash on`
over USB or through an authenticated admin CLI session on supported
firmware. With opt-in off, a matching part carrying a
channel-tag rule is rejected and existing channel-tag rules are inactive.

### Flood packets

E3 requires tag `08` and matches only flood routes. For example, `81 00`
selects ordinary and anonymous requests, `10 00` selects adverts,
`04 00` selects `TXT_MSG`, and `00 03` selects path and trace. Bits
12–14 can select raw types that the local firmware does not classify.
A rule only acts on packets the firmware makes available for forwarding.
The relay cannot distinguish room-server and companion traffic from the
`TXT_MSG` type alone. Node matching uses the same on-air fields as
`src=`, `dst=` and `peer=`. Adverts and anonymous requests carry a
source key. Other supported packet types expose only a one-byte address,
even if the rule specifies a longer node prefix. This is a traffic
selector. Use `09` for a verified full advert-origin key. Tags `06`
and `13` are mutually exclusive.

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
Forward rules cannot use either throttle field (`04` or `0A`).
Changing only order or lease preserves hit counters and throttle budgets.

### Schema version 02 behavior

Literal text and lists compare case-sensitive bytes from decrypted group text.
NUL bytes are invalid in either field. Literal text has no regex operators.
Exact-name lists compare the display name as sent, with no look-alike folding.
A channel-tag rule with any of the new content predicates requires a channel
key to decrypt the message.

The unfamiliar-name field `15` counts a shadow match before the message can
train the local scorer. Missing names and unavailable or warming-up scorer
memory skip the match. The rule does not forward or drop anything itself.
Combining it with a forward action, probability, a throttle or self-renewal
is invalid. The counter counts matches that reach the rule in normal order.
Display names do not identify the author.

Self-renewal `18` is optional and applies only to drop rules. Both values
are nonzero and the extension and initial lease each fit within the maximum
lifetime, which is at most 24 hours. A drop updates expiry to the later of
the current expiry and the time of the drop plus the extension, capped at
the receipt time of the latest accepted signed assertion plus the maximum
lifetime. An expired rule cannot renew. A signed clear takes effect
immediately. A newer signed assertion restarts the maximum lifetime from its
receipt. For an unchanged active rule, expiry is kept if it is later than the
refresh's own lease, as described under revisions and renewal. Duplicate
packets discarded by normal receive handling and packets admitted by the
rule's throttle do not renew the lease.

Examples of complete target blocks using schema version `02`.

| Effect | Bytes |
| --- | --- |
| Drop Public group text containing the literal `BEACON` | `00 0F E0 0D 35 01 01 01 16 07 01 42 45 41 43 4F 4E` |
| Count unfamiliar names on Public through first relay `08`, without changing forwarding | `00 0B E0 09 36 01 01 01 0B 01 08 15 00` |
| Drop flooded requests for 15 minutes, extend 15 minutes after a drop, and stop after one hour | `00 0E E3 0C 37 08 02 01 00 14 01 01 18 02 01 04` |

## Worked target blocks

| Effect | Complete target block |
| --- | --- |
| Drop Public text with adjacent relays starting `ED` then `C3`, anywhere on the path | `00 0D E0 0B 38 01 01 01 0E 05 00 01 ED 01 C3` |
| Exempt the exact displayed name Alice on Public from later rules by this publisher, order `10` | `00 13 E0 11 37 01 01 01 12 05 41 6C 69 63 65 0C 01 01 0D 01 10` |
| Drop 48-byte group text on on-air channel tag `AA`, with local channel-tag opt-in | `00 0A E0 08 39 06 01 AA 0F 02 30 30` |
| Drop flooded adverts whose origin key starts `A1 B2 C3 D4` | `00 0F E3 0D 3A 08 02 10 00 13 06 01 04 A1 B2 C3 D4` |

The BBN Brew development firmware supports all of these fields. Builds
with older filter engines skip rules with `12` or `13`.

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

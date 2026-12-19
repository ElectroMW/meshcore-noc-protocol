# Packet-filter schemas 01 and 02, version 01

Schema `01` defines packet-filter rules. Schema `02` accepts those same
rules and adds spam mode and threshold controls. These schema definitions
apply to the rule bytes inside a NOC target block.

## Revisions, renewal and clears

A revision is the UTC Unix issue time in seconds. All parts of a revision
carry that same value. A newer revision updates the records it carries.
The repeater keeps existing records that it does not receive again until
their original deadlines. A publisher can therefore send its full desired
set at each refresh, and a repeater that misses a part keeps the previous
lease for the rules in that part.

A filter rule is identified at the receiver by the publisher's full public
key, schema ID and rule ID. An assertion with the same identity adds or
replaces the rule and renews its lease. A clear removes that rule immediately.
The default lease ends one hour after issue. The reference receiver permits
up to 60 seconds of publisher clock lead and caps the remaining lease at one
hour from receipt. A valid clock is required to accept updates. Expiry is
tracked on a monotonic clock after receipt.

Matching blocks in each part are checked as one transaction. A malformed
rule or insufficient capacity rejects the matching updates in that part.
Parts can apply independently in any arrival order within a revision. The
reference receiver rejects an older revision once it accepts a newer one
from the same publisher. Active rules and replay tracking are RAM-only in
the reference firmware. A reboot clears them.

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
| Extended drop rule | `E0 <length> <id> <fields...>` | Drop eligible group text that matches all fields |
| Clear a rule | `E2 01 <id>` | Clear the sender's rule with that ID in this schema |

The fixed profiles use their opcode as their rule ID. An extended rule ID
can be `01` through `DF` except `12` and `13`. The length in an extended rule
counts all bytes after the length byte, including the rule ID. Each field
is encoded as `<tag> <length> <value>`. The rule needs tag `01` and at least
one other tag. A tag can appear once per rule. Each rule ID can appear once
across the matching target blocks of a part.

| Tag | Value |
| --- | --- |
| `01` | One or more distinct channel aliases from the table below |
| `02` | Pattern matched against the displayed sender name |
| `03` | Pattern matched against the message text |
| `04` | Nonzero throttle interval in seconds, encoded as a little-endian unsigned 16-bit value. At most one matching message per interval is forwarded |
| `05` | Inclusive minimum and maximum hop counts as two bytes. Maximum `FF` means unbounded |

The pattern fields use the installed packet filter's pattern language and
size limits. Sender patterns match displayed names. They do not authenticate
the message author.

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

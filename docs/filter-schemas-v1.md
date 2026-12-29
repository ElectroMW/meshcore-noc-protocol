# Packet-filter schemas 01 and 02, versions 01 to 03

Schema `01` defines packet-filter rules. Schema `02` accepts those same
rules and adds spam mode and threshold controls. These schema definitions
apply to the rule bytes inside a NOC target block.

Schema version `02` adds fields `15` through `18`. Schema version `03` adds
fields `19` through `1E`, mode `03` of field `16`, and exact channel names of
up to 31 bytes in field `07`. Use version `03` when publishing any of those,
version `02` when publishing `15` through `18` without them, and version `01`
otherwise. The schema IDs and NOC packet framing stay the same. The version
is a label for the publisher. A receiver accepts any nonzero version and
decides by field and value, not by version (see "Older builds" below).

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

Each part is applied as one transaction. A part whose framing is malformed, or
whose rules do not fit in the table, is refused and nothing in it applies. A
rule that is merely left out (see "Filter records") does not fail the part.
Parts can apply independently in any arrival order within a revision. The
reference receiver rejects older revisions and duplicate part indexes.
It saves the newest accepted revision per publisher before applying rules.
A reboot clears active rules and the part bitmap. The next update must
have a higher revision than the saved checkpoint. Before the first
checkpoint, a previously signed part may still be accepted.

## Capacity and local policy

The NOC transport sets no rule-table size. In the reference firmware, local
rules have their own table, with 32 slots in the default build. NOC uses a
separate RAM table with 16 slots, shared by both schemas. (Earlier
schema-01-only firmware had eight.) Any enrolled publisher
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
A receiver sorts what it finds into three outcomes.

- **Part refused.** Nothing in the part applies. This happens when the bytes
  cannot be told apart: field tag `00`, a tag given twice in one rule, a field
  length past the end of its rule, a record length past its block, bytes left
  over, a rule ID that is not allowed or is used twice in the part, a record
  that is not a rule, a clear or an `E4`–`EF` record, a spam record (`E1`) with
  a new length, a mode or threshold outside its range (this applies to `E1`
  only; for every other field a bad value leaves out the rule) or a schema other
  than `02`. A part is also refused when its rules that do apply do not fit in the table.
  It also happens when a rule that would be left out has an action (`0C`)
  other than `00`, because that may be a let-through and a block beside it
  would then stop more than was signed. The check covers one part: the receiver
  does not look at other parts. A part that holds only let-throughs is valid, and
  a publisher can send let-throughs first, in parts without blocks. Each rule
  applies, or is left out, on its own, and the refusal applies only to a part
  that holds a let-through the build cannot accept.
- **Rule left out.** Anything else wrong or new inside one rule: a field tag
  the build does not know, a length, value or combination it does not accept,
  a field it cannot match (for example `12` in firmware whose filter has no
  look-alike names, or a channel tag while `noc chanhash` is off). The rule is
  not applied, any previous version of the same rule from this publisher and
  schema is removed, and the rest of the part applies. The receiver never
  drops only the field, since the rest of the rule would then match more than
  was signed.
- **Applied.** Every field is accepted and the rule fits the table.

Every rule limit in this document is of the second kind unless it says
otherwise.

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
| `07` | E0 | One exact channel name, UTF-8 without a terminator or control characters, 1 to 31 bytes. A name of 16 bytes or more must start with `#`. The key comes from the exact bytes, so capitals count |
| `08` | E3 | Nonzero 16-bit payload-type mask, little-endian. Bit n selects raw payload type n |
| `09` | E3 | One full 32-byte verified advert-origin public key |
| `0A` | E3 | Empty value. Give each verified advert origin its own throttle budget |
| `0B` | E0, E3 | Prefix of the first relay in a flooded path, 1 to 3 bytes in on-air order |
| `0C` | E0, E3 | Action byte, one byte long. `00` drop (default), `01` forward. Any other value or length leaves out the rule and refuses the whole part |
| `0D` | E0, E3 | Order byte, lowest first. Default `80` |
| `0E` | E0, E3 | Flood path chain. One flags byte followed by 1–4 adjacent entries, each encoded as a length of 1–3 and that many bytes in on-air order |
| `0F` | E0, E3 | Inclusive minimum and maximum payload lengths, one byte each. Maximum `FF` means unbounded |
| `10` | E0, E3 | Comma-separated canonical region names, 1–31 bytes in UTF-8, with no empty name (no leading, trailing or doubled comma). Use `unscoped` for an unscoped flood. Unknown names match nothing |
| `11` | E0, E3 | Nonzero path-width mask. Bits 0, 1 and 2 select 1-, 2- and 3-byte hashes. Other bits must be zero |
| `12` | E0 | Exact displayed sender name, 1–31 bytes in UTF-8. Matches case-sensitively after folding look-alike letters, as with `srcname=`. Firmware whose filter has no `srcname=` (the schema-01-only build) leaves the rule out, although `noc caps` still reports `fields` as usual |
| `13` | E3 | Node role `01` source, `02` destination or `03` either. Follow with 1–8 node prefixes, each encoded as a length of 1–4 and that many bytes |
| `14` | E0, E3 | Lease byte in 15-minute units, `01`–`60`. Default `04` (one hour) |
| `15` | E0 | Empty value. In shadow only, count otherwise-matching messages from unfamiliar display names |
| `16` | E0 | One mode byte followed by 1–63 literal text bytes, none of them `00`. Mode `01` contains, `02` starts with and `03` the whole text exactly (version `03`). Any other mode leaves out the rule |
| `17` | E0 | One to four exact display names, each preceded by its byte length. Up to 31 bytes total, lengths included. Each name is 1–31 bytes of valid UTF-8 with no control characters |
| `18` | E0, E3 | Two bytes in 15-minute units. Extension after a drop, then maximum lifetime from receipt of the signed assertion |
| `19` | E0, E3 | Repeated encrypted block (version `03`). One width byte, 4 to 8, then 1 or more blocks of that width. The field is 5 to 61 bytes and the blocks fill it exactly |
| `1A` | E0, E3 | Not readable here (version `03`). Mode byte `01`, then 0 to 4 names of channels to spare, each as a length of 2–31 and a `#` name. The field is 1 to 64 bytes |
| `1B` | E0, E3 | Allowance (version `03`). Exactly three bytes: who (`00` everyone, `01` only names not heard before), count by (`00` the whole rule, `01` each first relay), allowance `01`–`0F` |
| `1C` | E3 | Route (version `03`). One byte: `01` flooded, `02` routed, `03` both. Without it, flooded only |
| `1D` | E0, E3 | Count only (version `03`). Empty value. The rule counts what it would have stopped and stops nothing |
| `1E` | E0 | Ignore capitals (version `03`). Empty value. Makes `16` and `17` in the same rule match with ASCII capitals folded |

The entry-relay field `0B` requires at least one recorded hop and a path
hash at least as wide as the prefix. It is combined with the rule's other
predicates. It matches the reported route, which does not authenticate the
relay. For `0E`, flag bit 0 anchors the chain to the first entry and bit 1
anchors it to the last. With neither flag, the chain may occur anywhere.
All other flag bits must be zero. The path hash must cover the longest
entry. Use at most one of `0B` and `0E`. If `11` is also present, the
allowed widths must overlap the widths required by the path predicate.

Builds from before the independent-rule skip change (for example the
`5508e5e1` build) refuse the whole part when one rule holds a field or value
they do not implement. Send newer fields in separate parts if those builds are
still subscribed.

### Group text

E0 requires exactly one channel selector from tags `01`, `06` and `07`.
Alias- and name-based rules also require a sender or text pattern,
throttle, hop range, entry relay, path chain, payload length, region,
path width, exact sender name, literal text, exact-name list or shadow
unfamiliar-name condition. Tags `02`, `12` and `17` are mutually exclusive.
Tags `03` and `16` are mutually exclusive.
Aliases match through the locally configured channel key, and an unconfigured alias matches no traffic.
A `07` name that starts with `#` and has at least one more byte matches by a key worked out from its
exact bytes, whatever its length (2 to 31 bytes in all), as long as the owner has
not stored a channel of the same name. If they have, their key is used. This holds for names of 15 bytes or
fewer as well as for 16 to 31. A name that does not start with `#` needs the owner's stored channel and
matches nothing without it. A rule that learns names (`15`, or `1B` with who `01`) acts only on
channels the owner stores, so a derived key never serves it.
Patterns `02` and `03` are the packet filter's `sender=` and `text=` patterns: top-level `|` alternation
(no groups, `(` and `)` are ordinary characters), at most 8 alternatives, none empty. `02` is 1 to 31 bytes
and `03` is 1 to 63 bytes, with no `00` byte. Each alternative is compiled by the filter's small regex
engine, which allows at most 29 symbols (each `^`, `$`, `.`, `*`, `+`, `?`, escape pair, character class
or literal byte is one) and a shared 39 bytes for the contents of all its character classes, counting one
extra byte per class and per backslash inside one. The engine's limit is in bytes, not in a number of
classes. A pattern over any limit leaves out the rule. Sender patterns match the displayed name and do not authenticate the
message author.

For everyone, rule `36` drops Public group text whose first relay starts
with `08 7F`. The complete target block is `00 0A E0 08 36 01 01 01 0B 02 08 7F`.

Tag `06` can match flooded group text without a channel key. When combined
with a sender or text pattern, the receiver still needs to decrypt the
packet before it can evaluate that pattern. All channels sharing the same
on-air tag can match. Enable hash-based feed rules with `noc chanhash on`
over USB or through an authenticated admin CLI session on supported
firmware. With opt-in off, a rule carrying a channel tag is left out and any
earlier version of it is removed; the rest of the part applies. If that rule's
action (`0C`) is other than `00`, the whole part is refused, as for any rule
left out that may be a let-through.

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

Literal text and lists compare case-sensitive bytes from decrypted group text,
unless the rule carries `1E` (see schema version `03`).
NUL bytes are invalid in either field. Literal text has no regex operators.
Exact-name lists compare the display name as sent, with no look-alike folding.
Literal mode `01` matches text that contains the bytes, `02` text that starts
with them and `03` (version `03`) text that is exactly them.
A channel-tag rule with any of the new content predicates requires a channel
key to decrypt the message.

The unfamiliar-name field `15` counts a shadow match before the message can
train the local scorer. Missing names and unavailable or warming-up scorer
memory skip the match. The rule does not forward or drop anything itself.
Combining it with a forward action, probability, a throttle or self-renewal
leaves out the rule. The counter counts matches that reach the rule in normal order.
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

Self-renewal, literal text and the unfamiliar-name field (`18`, `16`, `15`)
are left out of a rule if they sit beside a field they cannot combine with:
`15` with a forward action, a throttle or `18`; `18` with a forward action or
an initial lease longer than its maximum lifetime; `16` with `03`; and `17`
with `02` or `12`.

Examples of complete target blocks using schema version `02`.

| Effect | Bytes |
| --- | --- |
| Drop Public group text containing the literal `BEACON` | `00 0F E0 0D 35 01 01 01 16 07 01 42 45 41 43 4F 4E` |
| Count unfamiliar names on Public through first relay `08`, without changing forwarding | `00 0B E0 09 36 01 01 01 0B 01 08 15 00` |
| Drop flooded requests for 15 minutes, extend 15 minutes after a drop, and stop after one hour | `00 0E E3 0C 37 08 02 01 00 14 01 01 18 02 01 04` |

### Schema version 03 behavior

Fields `19` through `1D` aim rules at spam the repeater cannot read and limit
what a rule costs everyone else. `1E` makes literal text and names ignore
capitals. Every combination not listed as allowed leaves out the rule.

**Repeated block (`19`).** Matches a group message whose encrypted part holds,
at any whole 16-byte block except the first, a block that starts with one of
the field's byte strings. The payload is a one-byte channel tag, a two-byte
check and whole blocks; the compared bytes start at payload offset `3 + 16k`
for `k` of 1 or more. A payload that is not a whole number of blocks, or has
none, never matches. It needs no key. The same string twice is accepted.
Requires `06`, a drop action, and none of `01`, `02`, `03`, `07`, `09`, `0A`,
`12`, `13`, `15`, `16`, `17`, `1A`, `1E` or `1B` with who `01`. In an E3 rule
the mask must be group text, Group Data or both. May carry `04`, `05`, `0B`,
`0E`, `0F`, `10`, `11`, `14`, `18`, `1D`, the order `0D`, `1B` with who `00`
(which needs `04`, as `1B` always does) and, in an E3 rule, `08` and `1C` with
value `01`. `1A` may carry the same list.

**Not readable here (`1A`).** Matches only a group message with whole blocks
that no key the repeater holds authenticates: the keys it stores, the keys of
the field's named channels, and keys that other features have saved (the bot's
channel, the fleet's, ham mode), on or off. Only the message check is worked
out and nothing is decrypted. Names become keys from their exact bytes and must
start with `#`; a name that repeats another, or whose tag differs from the
rule's `06`, leaves out the rule. Needs a drop action and none of `01`, `02`,
`03`, `07`, `09`, `0A`, `12`, `13`, `15`, `16`, `17`, `19`, `1E` or `1B` with
who `01`. An E0 rule needs `06`.
An E3 rule needs a group-only mask and one of `06`, `0B`, `0E` or `05` equal to
`00 00` (the first relay itself). `noc chanhash off` turns off a `1A` rule even
without `06`. A `1A` field with nothing after the mode byte is valid.

**Allowance (`1B`).** Needs `04`, a drop action, and none of `0A`, `15` or `18`.
The first `allowance` matches are let through, the rule's own `04` interval then
refills one at a time. Who `00` slows everyone; who `01` slows only a display
name not heard before on a channel the owner stores. Who `01` needs a rule on an
alias or named channel, no `02`, `06`, `12`, `16`, `17`, `1E`, and is never
sent in an E3 rule. Count by `01` keeps one allowance per first relay (at the
width the packet uses), shared across 16 entries over all rules; when the table
is full or the path is empty, the rule's own allowance is used. Count by `01`
cannot combine with a routed `1C`.

Memory of names for who `01` is separate from the spam scorer: 112 places, at
most 96 established, keyed hashes, in RAM only. A name is heard once it is
established (twice, at least 3 minutes apart) or 2 minutes into probation. No
name counts as new for the first hour after a start.

**Route (`1C`).** `01` is the same as leaving it out. `02` and `03` add routed
packets, only for an E3 rule whose mask is text messages, traces or both, with
`04` or `1D`, a drop action, count by `00`, and none of `05`, `06`, `09`, `0A`,
`0B`, `0E`, `10`, `11`, `18`, `19`, `1A`. `13` is allowed only with a
text-only mask. A routed packet that was let through counts once if it is
sent again within 60 seconds and fewer than 16 other routed packets were let
through since. A routed rule slows or counts; it never blocks. `1C` in an E0
rule leaves out the rule, whatever its value.

**Count only (`1D`).** Needs a drop action and cannot combine with `15` or
`18`. With `04` or `1B` it counts only what the allowance would have slowed.
The count shows as `shadow` in `noc rules`. Later rules still decide the
packet. A channel rule with only a selector and `1D` is valid.

**Ignore capitals (`1E`).** An empty field. It makes the rule's literal text
(`16`) and exact-name list (`17`) match in any capitals, so `FREE BTC`,
`free btc` and `Free Btc` are one rule. Only the ASCII letters fold: `A`–`Z`
equal `a`–`z`, and every other byte, UTF-8 included, must still match
exactly, so an accented capital does not equal its lower-case letter. It
applies to every `16` and `17` in the rule. The rule is left out if `1E` has
any value, if it has neither `16` nor `17`, if it sits beside `02`, `03` or
`12`, if it is in an E3 rule, or if it is beside `1B` with who `01`. Fields
`02`, `03` and `12` are matched by the packet filter itself, which is
unchanged, so use `17` with `1E` for sender names.

**Literal mode `03`.** The whole message text, exactly: its length must equal
the field's literal length. With `1E` the comparison folds ASCII capitals; without
it, bytes must be equal.

**Long channel names (`07`).** Names of 16 to 31 bytes, which an owner cannot
store but whose key can be worked out, must start with `#`. Firmware from before
this change refuses the whole part when it meets one, so do not send one while
any such build is subscribed.

Example target blocks using schema version `03`. The rule IDs are arbitrary.

| Effect | Bytes |
| --- | --- |
| Drop Public text containing `free` in any capitals | `00 0F E0 0D 3B 01 01 01 16 05 01 66 72 65 65 1E 00` |
| Drop Public text that starts with `free` in any capitals | `00 0F E0 0D 3C 01 01 01 16 05 02 66 72 65 65 1E 00` |
| Drop Public text that is exactly `free` in any capitals | `00 0F E0 0D 3D 01 01 01 16 05 03 66 72 65 65 1E 00` |
| Drop Public text that is exactly `free`, capitals significant | `00 0D E0 0B 3E 01 01 01 16 05 03 66 72 65 65` |
| Drop Public text sent by `Bob`, `BOB`, `bob` or any other capitals of it, but not `Bobby` | `00 0E E0 0C 3F 01 01 01 17 04 03 42 6F 62 1E 00` |
| Drop Public text containing `free` in any capitals, sent by `Bob` in any capitals | `00 15 E0 13 40 01 01 01 16 05 01 66 72 65 65 17 04 03 42 6F 62 1E 00` |

The last row is one rule with both conditions, so it matches only a message
that satisfies both.

## Older builds

A receiver sorts a rule by its tags and values, not by the part's schema
version. Builds from the independent-rule skip change on (the 0.7.0 code and
later) leave out any rule that holds a tag above the build's last field, the
value of `noc caps` `fields=`, and any value above their highest known one. They
never apply a rule without the field they did not understand, so nothing
widens. A part that also holds a good rule still applies that rule.

| Build | `fields=` | Rule with `1E` | Rule with `16` mode `03` |
| --- | --- | --- | --- |
| BBN Brew 0.7.0 | `1D` | left out | left out |
| Build with `1E` | `1E` | applied (if valid) | applied |
| Builds before the skip change (such as `5508e5e1`) | no `noc caps` | whole part refused | whole part refused |

A publisher that wants a fallback for builds that skip a new field can send
the fallback as a separate rule with a different ID. The feed is one way, so
the hub cannot read a repeater's `noc caps`. Remember the combining rules for
a let-through: a rule with `0C 01` that a build leaves out refuses the whole
part.

## Worked target blocks

| Effect | Complete target block |
| --- | --- |
| Drop Public text with adjacent relays starting `ED` then `C3`, anywhere on the path | `00 0D E0 0B 38 01 01 01 0E 05 00 01 ED 01 C3` |
| Exempt the exact displayed name Alice on Public from later rules by this publisher, order `10`. Needs schema version `02` for `17` | `00 14 E0 12 37 01 01 01 17 06 05 41 6C 69 63 65 0C 01 01 0D 01 10` |
| Drop 48-byte group text on on-air channel tag `AA`, with local channel-tag opt-in | `00 0A E0 08 39 06 01 AA 0F 02 30 30` |
| Drop flooded adverts whose origin key starts `A1 B2 C3 D4` | `00 0F E3 0D 3A 08 02 10 00 13 06 01 04 A1 B2 C3 D4` |

The `Alice` example uses `17`, which compares the name exactly as sent. Field
`12` does the same job with look-alike letters folded, but schema-01-only
firmware leaves out a rule with `12`, so it is not used in an example meant
for every build. The block above holds a forward (`0C 01`). A build that does
not know `17` refuses the whole part, as described under "Older builds", and
does not apply the block without its let-through.

The BBN Brew 0.7.0 firmware accepts fields through `1D` and long `07` names;
its `noc caps` shows `fields=1D`. Field `1E` and mode `03` of `16` arrive in a
later build, which shows `fields=1E`. Builds with older filter engines leave
out rules with `12` or `13`.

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

The record exists only in schema `02`: a schema `01` part that holds it is
refused. A mode other than `00`–`02` or `FF`, a threshold above `64` other than
`FF`, a different length or a second record in one part also refuses the part.
A repeater must opt in locally (`filter spam feed on`) to apply this record.
With the opt-in off, only this record is left out and counted as skipped; the
rest of the part applies. Firmware built for schema `01` alone does not
support schema `02` at all.
The feed can strengthen the effective spam policy. It does not rewrite or
weaken the operator's saved configuration. Model weights and synchronization
are outside this record.

## Change log

- Schema version `03`. Documents every field the firmware accepts through
  `1E`: adds `19`–`1D`, `1E` ignore capitals and mode `03` of `16`; `07` takes
  names up to 31 bytes. Corrects the spec to the firmware as built: bad values
  leave out the rule instead of refusing the part, and a rule left out with an
  action other than `00` refuses the part; the feed table has 16 slots in both
  schemas; the `Alice` let-through example uses `17`, because `12` is not in
  schema `01` builds. Adds the older-builds table.
- Earlier text: schema versions `01` and `02`, refresh keeps a renewed lease,
  additive filtering and renewal fields.
- Second pass. Clarifies the three outcomes, the receiver's slot budget, `07`
  names, pattern limits for `02` and `03`, what `19` and `1A` may carry, and
  let-throughs sent in their own parts.

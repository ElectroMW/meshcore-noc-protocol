# NOC publisher handback

This handback covers the revised channel aliases for schema 01 and schema 02
version 01. The packet layout, application ID, schema IDs and schema version
bytes are unchanged. The old prototype used different meanings for aliases
01 through 04. Use the publisher table below with the firmware commits listed
here. The historical protocol tag captures the earlier examples.

## Firmware to pair with the publisher

| Deployment | Commit | Support |
| --- | --- | --- |
| [Schema 01 repeater filter](https://github.com/ElectroMW/MeshCore/tree/repeater-filter-noc-schema-01) | `41fe1e43` | Schema 01. Eight feed slots |
| [Schema 02 repeater filter](https://github.com/ElectroMW/MeshCore/tree/repeater-filter-noc-schema-02) | `93fde636` | Schemas 01 and 02. Sixteen shared feed slots |
| [BBN Brew 0.5.0 integration](https://github.com/ElectroMW/MeshCore/tree/integrate-noc-bbn-brew) | `e21470b1` | Schemas 01 and 02. Sixteen shared feed slots. Existing Dale Spam9b scorer |

All three passed their native packet-filter suites with 358, 360 and 344
test cases respectively. All three built for the RAK4631 repeater. The
new alias test covers each configured key, reversed channel-store order,
the distinction between Public and #public, and rejection of alias 08.
Radio interoperability still needs a bench check.

## Alias table

| Byte (hex) | Filter channel name | MeshRank messages over seven days |
| --- | --- | ---: |
| `01` | `Public` | 48,276 |
| `02` | `#test` | 69,410 |
| `03` | `#wardriving` | 33,804 |
| `04` | `#ping` | 10,491 |
| `05` | `#bot` | 8,234 |
| `06` | `#testing` | 3,427 |
| `07` | `#weather` | 2,293 |

The counts come from the global MeshRank snapshot on 19 December 2026.
Each listed channel was active on all seven reported days. `#pesa` appears
in the data but has no assigned alias. Public is the built-in MeshCore
channel. The `#public` hashtag is a distinct channel.
[MeshRank activity data](https://meshrank.net/api/channel-directory?channelIdentityVersion=2)

A receiver resolves each alias by exact channel name in its local filter
store. It matches a message only after successful decryption with the
configured channel key. For example, `filter chan add #weather` makes
`07` usable on a repeater. The feed uses its own channel, `#noc` by default.

## Publisher checklist

1. Send a MeshCore Group Data flood on `#noc` under application ID
   `0xFFB7`. Use the standard hashtag channel key
   `ba80f1c6c174f1b3a2e46494489b1e79`. Sign each part with the published
   identity key that repeater operators enroll with `noc trust`. The signed
   bytes are `B7 FF` followed by the feed bytes from revision through the
   last target block. Group Data length, padding, and the radio path are
   outside that signature.
2. Use schema `01` version `01` for filter rules intended for both firmware
   generations. Use schema `02` version `01` for Spam9b controls in BBN Brew.
   When a revision uses both schemas, give all parts the same Unix-second
   revision and total, and a different part index for each part. The
   receiver's revision cursor is shared across schemas for that publisher.
3. Keep target blocks within 102 bytes per part. Each part can apply
   independently. A refresh renews only the rules it carries. Omitted rules
   keep their original deadlines. Use `E2 01 <rule-id>` for a rule that must
   clear immediately. The clear uses the same publisher and schema as the
   assertion and must target the receivers that hold the rule.
4. Use a UTC-synchronized clock on the receiver. A revision expires after
   an hour from issue, with up to 60 seconds of publisher clock lead
   tolerated and at most one hour of effect after receipt. Leases and replay
   tracking live in RAM. The repeater checks expiry on a monotonic timer
   once a part is accepted.
5. Have an operator run `filter spam feed on` before sending an `E1` part
   to that repeater. Separate spam controls from filter rules in different
   parts if receivers may opt in differently. Local filter rules run first
   and use their own table.

### Worked Public rule

This target block drops Public group text starting with `BEACON` on all
subscribers with the built-in channel configured. The outer revision,
part and schema fields and signature are omitted from the example.

```text
00 0F E0 0D 35 01 01 01 03 07 5E 42 45 41 43 4F 4E
```

`00` targets everyone and `0F` counts the rule bytes. The `E0` record
uses rule ID `35`. The channel-list field `01 01 01` selects alias `01`
and the pattern field encodes `^BEACON`. To remove that rule immediately,
send the block `00 03 E2 01 35` in a newer signed revision under the same
schema.

## Remaining design work

Direct channel names and channel-hash matching remain ideas for a later
schema revision. Current receivers reject unknown tags in a matching
extended rule. Send only the seven assigned aliases with these builds.
Additional selectors for advert origin, by-type hop or throttle rules,
and flooded direct-message filtering are also outside this update.

For the radio check, enroll one publisher on two repeaters and put the
intermediate repeater in a forwarding pause. Send an assertion and then a
clear targeted at the downstream repeater. Verify that the downstream
repeater applies and clears the rule and that ordinary chat remains
blocked at the paused relay. Standard routing, local filtering and hop
limits still apply.

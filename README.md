# MeshCore NOC Protocol

NOC is a firmware-agnostic protocol for sending signed, targeted traffic-control instructions over MeshCore. Versioned schemas let implementations define their own filtering rules and controls. Other meshes can reuse the protocol with their own transport binding.

## Protocol v1.1.0

- [Packet diagram and worked CLI examples (PDF)](docs/NOC%20protocol%201.0.pdf)
- [Complete packet diagram (PNG)](docs/NOC%20protocol%201.0.png)
- [Schema ID registry](schema-ids.json)
- [Packet-filter schemas 01 and 02, versions 01 and 02](docs/filter-schemas-v1.md)

The packet diagram covers the common wire format. The filter schema guide
defines the rule fields, lease options and extension handling for this release.

The MeshCore binding carries NOC in Group Data under pilot application ID `0xFFB7`. A publisher signs each packet part with its MeshCore identity key. Subscribers can apply an update to everyone on the feed, a named group such as `bbn-repeaters`, or a repeater selected by a public-key prefix or full key. Each part of a multipart update can be verified and applied independently.

The protocol release version identifies this specification. On the wire, the one-byte schema ID and one-byte schema version tell the receiver how to read the rule records. The [registry](schema-ids.json) is the source of truth for schema allocations. Schema IDs belong to NOC and are distinct from MeshCore Group Data application IDs.

Within a schema ID, versions are additive. Use a new schema ID if an extension changes how existing bytes are read or changes their meaning. A schema defines how readers skip extensions they do not understand, so one newer part can still carry rules for older receivers.

The target blocks occupy up to 102 bytes of the 173-byte application payload.
The feed header uses 7 bytes and the signature uses 64 bytes. The schema
defines how revisions change policy and how aliases resolve. Each implementation
chooses its storage limits. The packet-filter schema guide defines exact channel names,
opt-in raw channel tags, flood payload and hop predicates, and authenticated
advert-origin controls.

## Request a schema ID

Open a pull request adding an entry to [schema-ids.json](schema-ids.json), following the approach used by [MeshCore’s application ID registry](https://github.com/meshcore-dev/MeshCore/blob/main/docs/number_allocations.md). Include the requested ID, implementation and maintainer, and a link to documentation for the proposed schema. IDs and versions are decimal integers in the registry. Use an unassigned ID from 3 through 255. The ID is allocated when the pull request is merged.

## Packet diagram

![NOC protocol 1.0 packet diagram and worked examples](docs/NOC%20protocol%201.0.png)

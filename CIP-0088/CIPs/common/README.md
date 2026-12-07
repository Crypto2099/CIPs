# CIP-88: Common Properties

We use this common directory to declare some definitions that are shared across multiple points of the standard to
decrease redundant declarations and hopefully minify errors.

## CIP-88 Master CDDL Specification

The master, top-level CIP-88 CDDL specification is declared in [CIP-88 Master CDDL v1](./CIP88_Master_v1.cddl) and
[CIP-88 Master CDDL v2](./CIP88_Master_v2.cddl).

## URI Array

CIP-88 defines a "URI Array" as a well-formed array that can be used to declare URIs in metadata in a standardized way
that is easy to reconstruct when the length of a URI may exceed the string length available to on-chain metadata objects.

A URI Array is an array of two or more strings. Concatenating every entry in order, with no separator added, gives the
URI, which MUST be a valid `URI` as defined in
[RFC 3986, Section 3](https://www.rfc-editor.org/rfc/rfc3986.html#section-3). A relative reference is not valid here,
because the first entry always carries the scheme.

The first entry MUST be the URI's scheme followed by `:`, and optionally by `//` (`https://`, `ar://`, `ipfs://`,
`urn:`). The scheme follows the `scheme` rule of
[RFC 3986, Section 3.1](https://www.rfc-editor.org/rfc/rfc3986.html#section-3.1): a letter, then any combination of
letters, digits, `+`, `-`, and `.`. Each following entry holds part of the rest of the URI.

Each entry MUST be non-empty and no longer than 64 bytes, which is the limit Cardano places on a metadata string. A
valid URI contains only ASCII characters, with any other character percent-encoded
([RFC 3986, Section 2.1](https://www.rfc-editor.org/rfc/rfc3986.html#section-2.1)), so the 64-byte limit is also a
64-character limit.

**Example:** `["https://", "static.coolnftproject.io", "/images/icon.png"]` gives
`https://static.coolnftproject.io/images/icon.png`.

The CDDL rule for a URI Array is named `uri-array`, because the CDDL standard prelude
([RFC 8610, Appendix D](https://www.rfc-editor.org/rfc/rfc8610.html#appendix-D)) already defines `uri` as a text string
under CBOR tag 32. Cardano metadata allows neither CBOR tags nor text strings longer than 64 bytes, so the prelude type
cannot be used on-chain.

The [URI Array Schema](./uri-array.schema.json) gives the JSON Schema definition.

## Token Project Details Schema

CIP-25 and CIP-68 share commonality in that both represent token project "collections" that have many frequent/recurring
definitions that must be shared with explorers and marketplaces. We declare a common and shared structure for this 
"collection data" that is documented further at [Token Project Details v1](./Token-Project-Details_v1.md).
# Rule Institute

Legal materials encoded as typed Swift packages: statutes, judgments and regulation, one repository per document. A provision becomes a type whose construction proves the proposition holds, and an unknown fact stays unknown (`Bool?`, strong Kleene logic) instead of collapsing into a premature verdict.

This page is the entry point for people and agents. Every rule on the [Swift Institute](https://github.com/swift-institute)'s page holds here too, and these packages run its checks. What follows is what is particular to legal packages.

## Organizations

One organization per authority, named `swift-<jurisdiction>-<authority>` with the authority in the jurisdiction's official language: [swift-nl-wetgever](https://github.com/swift-nl-wetgever) and [swift-nl-hoge-raad](https://github.com/swift-nl-hoge-raad) for the Netherlands, [swift-eu-legislation](https://github.com/swift-eu-legislation) and [swift-eu-cjeu](https://github.com/swift-eu-cjeu) for the European Union, [swift-us-nv-legislature](https://github.com/swift-us-nv-legislature) for Nevada. The jurisdiction is an ordered ISO 3166 path (`nl`, `eu`, `us-nv`).

## Encoding

- **Literal.** A statute package is named by its official register key and a judgment package by its ECLI. It encodes the document as written: no interpretation, no vocabulary the document does not use.
- **Dated.** Statute packages follow dated consolidations of the official register. Judgment packages are written once.
- **Generated.** A statute package's text is produced by the encoder, never edited by hand. A package on an older encoding is regenerated, not patched.
- **Downward only.** A legal package depends on Swift Institute packages and on the legal packages its text cites. A judgment never depends on a statute: it states whether a statute applies as a proposition. The substrate (ternary logic, construction macros, test support) belongs to the Swift Institute, which never depends on anything here.

## State

GitHub is the only state outside the code: issues and the organization's private project. Prose is one `README.md` per package, as on the Swift Institute's page.

## Status

Private alpha. Packages land statute by statute, and the encoding may change until first tagged releases.

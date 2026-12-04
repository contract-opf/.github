# Open Playbook Format (OPF)

OPF is an open format for contract negotiation playbooks: what an organization
has agreed to before, what it intends, and what it will never accept, in one
JSON document that a reviewer, human or LLM, can read and cite.

A playbook has three sections, each binding differently at review time:

| Section | What it carries | Binding |
|---|---|---|
| **Evidence** | Cited history: what each past deal opened with, what it signed, which asks were refused. Every text points to the document that proves it. | Advisory |
| **Posture** | Negotiation intent, written as prose: leverage, risk appetite, what is flexible. | Soft |
| **Floor** | Hard lines, signed by the legal owner. A violation forces the outcome. | Binding |

## Repositories

- [**opf**](https://github.com/contract-opf/opf): the standard. Specification,
  JSON Schema, conformance vectors and clause taxonomies.
- [**playbook-engine**](https://github.com/contract-opf/playbook-engine): the
  reference compiler and Claude Code skill. Turns a folder of negotiated
  agreements into a validated, cited OPF playbook.
- [**contract-toaster**](https://github.com/contract-opf/contract-toaster): an
  open-source reviewer that consumes OPF. Reviews a counterparty draft against
  a playbook and returns an accept or a tracked-changes redline with footnoted
  reasons.
- [**playbooks**](https://github.com/contract-opf/playbooks): a published
  example playbook, pseudonymized.
  [Browse it](https://contract-opf.github.io/playbooks/).

## Start here

1. **Look at an example.** Open the
   [published playbook](https://contract-opf.github.io/playbooks/) to see the
   three sections and their citations.
2. **Derive your own.** Install
   [playbook-engine](https://github.com/contract-opf/playbook-engine) and run
   its Claude Code skill (`playbook-from-corpus`) over a folder of your signed
   agreements and the drafts exchanged along the way. The skill compiles the
   Evidence, drafts the Posture from a short interview, and lets you sign the
   Floor. A no-API-key quickstart runs over a synthetic corpus.
3. **Review with it.** Install the resulting `playbook.opf.json` into
   [Contract Toaster](https://github.com/contract-opf/contract-toaster), or
   into any tool that reads OPF.

Check any playbook with `pip install playbook-engine` and
`playbook validate playbook.opf.json`.

## Community

Share the format; keep your positions private. A playbook encodes one
organization's negotiating positions, and none of these tools publishes it.
Sharing a playbook is opt-in. Contributions to the format, the tools and the taxonomies are
welcome: open an issue or a discussion in the relevant repository.

OPF is a data format, not legal advice. Code and schemas are Apache-2.0; the
specification text is also CC-BY-4.0.

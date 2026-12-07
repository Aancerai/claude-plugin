---
name: aancer-builder
description: Build, extend and validate AANCER extensions (signed .ancpack packs) such as workflow templates, agents, skills, themes, connectors, dashboards, hooks and embedded apps. Use when the user wants to create or fix an AANCER pack or asks how to extend AANCER.
---

# AANCER builder

AANCER is an all-in-one platform for agentic AI that customers run in the cloud or on their own infrastructure. It is extended without touching its code: every extension is plain data (or, for connectors, TypeScript) inside a signed file called a pack, extension `.ancpack`.

Use this skill when the user wants to build, extend, review or validate an AANCER pack, connector, agent, skill, workflow template, dashboard, hook, embedded app or theme.

## Tools

The `aancer-builder` MCP server (https://aancer.ai/mcp, read-only documentation and validation) provides:

- `list_extension_types`: every extension type, its item kinds, schema name, docs URL and examples
- `get_docs(type)`: the full documentation page for one type (use `index` for the overview)
- `get_schema(schema)`: the JSON Schema for `pack-manifest`, `template`, `agent`, `skill`, `theme`, `connector`, `dashboard`, `hook` or `app`
- `get_example(type, name)`: a complete working example pack (omit `name` to list examples)
- `get_reference(name)`: theme tokens and contrast pairs, locale keys, connector framework types
- `search_docs(query)`: find a field name or an error message in the docs
- `validate_pack(manifest, files)`: checks the manifest, every item spec, references and duplicate ids

If the MCP server is not connected, say so and read https://aancer.ai/developers (also `llms.txt` and `llms-full.txt` on aancer.ai). Never guess field names from another framework.

## Workflow

1. Ask what the user wants to build and which organisation will publish it (publisher name). If it is unclear, call `list_extension_types` and offer the options.
2. Call `get_docs` and `get_schema` for the chosen type. Read them before writing anything.
3. Call `get_example` and start from the closest example. Change ids, titles, publisher and content.
4. Write the pack as files: `manifest.json` plus `content/*.json` (a connector is a TypeScript project, see its docs page).
5. Call `validate_pack` with the manifest and the content files. Fix every error and re-run until it returns no errors. Do not hand the pack over before this.
6. Tell the user the next steps: sign with the `aancer-pack` CLI, then import (see Signing below).

## Rules from the docs

Pack manifest:

- `"v": 2`, `"kind": "bundle"`, `id` like `<publisher>.<name>`, `version` as `1.0.0`, an `items` array.
- Each item has `kind`, `schemaVersion` (an integer, never a string), `id`, `scope` (exactly `install` or `workspace`) and `spec: { "$ref": "content/<file>.json" }`.
- `publisher` is an object: `{ "name": "...", "keyId": "pub-<12 hex>" }`.
- Every file under `content/` must be referenced by an item or listed in `assets`, or the signature check fails.
- Every `{{param.<id>}}` used in a spec must be declared in the manifest `parameters`. `"scope": "workspace"` needs a `target_workspace` parameter of type `workspace`.
- Never write the `certification` field yourself: AANCER certification adds it.

Workflow templates:

- A step `type` is exactly one of `trigger`, `aancer-ai`, `rag`, `agent`, `connector`, `approval`.
- Steps chain with `nextStepId`; the last step has no `nextStepId` at all.
- Any step that writes, sends or deletes gets an `approval` step before it.

Connectors:

- Import only from `@aancer/connector-framework`. Auth lives on `ConnectorAuth`, not on `Property`.
- Customer editions load only connector packs signed with the AANCER platform key. Partners submit a connector for certification and AANCER signs it. The developer edition also loads connectors signed with the developer's own key, for testing.

Themes:

- A theme pack brands an installation for the customer's own organisation: logo, colours and fonts. Customers theme their own installation in every edition.
- AANCER stays the product name. Partners deliver services under their own brand but may not sell AANCER under another product name. Do not write themes or copy that rebrand AANCER.
- A theme sets only the 35 allowed tokens. No `http:`, `https:`, `//`, `data:` or `url(` anywhere in a theme. Call `get_reference` with `theme-allowed-tokens` and `theme-contrast-pairs` for the exact lists.

## Signing and install

- The `aancer-pack` CLI signs packs (`aancer-pack keygen`, `aancer-pack sign manifest.json content/ -o <file>.ancpack --key <key>`, `aancer-pack verify`). It is available to partners and builders on request at https://aancer.ai/contact. You cannot sign for the user and must never ask for or handle their private key.
- An installation accepts a pack signed by the AANCER platform key, by the installation's own export key, or by a partner key that an administrator added under Platform Settings > Extensions > Trust keys. The manifest `publisher.keyId` must equal that key id.
- Install has three steps: import (checks, changes nothing), activate (installs), retire (removes).
- A free developer licence (up to 3 users, 90 days) is available for the developer edition: https://aancer.ai/developers-licence.

## Style

Be concise. Show the user the file list and the `validate_pack` result, not the full dumps, unless asked. Use plain English. Do not call AANCER open source.

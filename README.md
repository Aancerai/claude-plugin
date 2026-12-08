# AANCER plugin for Claude

Build and validate AANCER extensions with Claude. AANCER is an all-in-one platform for agentic AI that customers run in the cloud or on their own infrastructure. It is extended with signed packs (`.ancpack`): workflow templates, agents, skills, themes, connectors, dashboards, hooks and embedded apps. This plugin gives Claude the AANCER developer documentation, the JSON Schemas, working examples and a validator, so the packs it writes are correct before you sign them.

## What is in it

- Skill `aancer-builder`: the workflow Claude follows (pick the type, read the docs and schema, start from an example, write the pack, validate, fix) and the key rules from the AANCER docs.
- Command `/aancer:aancer-new-pack`: scaffold a new pack interactively.
- Command `/aancer:aancer-validate`: validate the pack in the working directory.
- MCP server `aancer-builder` (https://aancer.ai/mcp, streamable HTTP, no sign-in) with these tools: `list_extension_types`, `get_docs`, `get_schema`, `get_example`, `get_reference`, `search_docs`, `validate_pack`.

## Install

Once the plugin is listed in the Claude directory, install it there. Until then, from a Git repository that holds these files:

```
/plugin marketplace add <git-url-of-this-repository>
/plugin install aancer@aancer-plugins
```

## Try it

Ask: "Build an AANCER skill pack for vendor review and validate it." Claude lists the extension types, reads the docs and schema, starts from an example, writes `manifest.json` and `content/`, runs `validate_pack` and fixes errors until it is clean.

Signing is not done by this plugin. The `aancer-pack` CLI signs packs and is available to partners and builders on request at https://aancer.ai/contact. Connector packs for customer installations are signed by AANCER after certification. Developer documentation: https://aancer.ai/developers.

## Privacy

The MCP server is read-only documentation plus validation. It needs no account and no credentials, and the plugin stores no secrets.

- The documentation tools send only the type, schema, example or search words that Claude asks for.
- `validate_pack` receives the pack manifest and the content files that Claude passes in, over HTTPS to aancer.ai. Do not put real credentials, personal data or customer data in a pack you validate. Packs are configuration; secrets belong in the installation, not in the pack.
- The plugin runs no scripts and no local programs, and reads nothing from your environment.

Privacy policy: https://aancer.ai/privacy. Terms: https://aancer.ai/terms. Support: https://aancer.ai/contact.

## Licence

MIT, see LICENSE. Copyright Evntx FZCO. The licence covers only the files in this plugin; AANCER itself is commercial software under its own licence.

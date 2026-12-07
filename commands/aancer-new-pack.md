---
description: Scaffold a new AANCER pack interactively (template, agent, skill, theme, connector, dashboard, hook or app)
argument-hint: "[type] [short description]"
---

Use the `aancer-builder` skill to scaffold a new AANCER pack in the current working directory.

Arguments from the user: $ARGUMENTS

Steps:

1. If the type is not given, call `list_extension_types` and ask which one the user wants to build. Ask for the publisher name and a short description of what the pack should do.
2. Call `get_docs` and `get_schema` for the type, then `get_example` and start from the closest example.
3. Create a folder named after the pack id, with `manifest.json` and `content/` files (a connector is a TypeScript project, follow its docs page).
4. Call `validate_pack` and fix every error until it is clean.
5. Report the files created and the next steps to sign (`aancer-pack sign`) and import the pack. Do not ask for a private key.

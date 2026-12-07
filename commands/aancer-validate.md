---
description: Validate the AANCER pack in the working directory with the AANCER validator
argument-hint: "[pack folder]"
---

Validate an AANCER pack folder with the `validate_pack` tool of the `aancer-builder` MCP server.

Folder: $ARGUMENTS (default: the current working directory)

Steps:

1. Read `manifest.json` and every file under `content/` in the folder. If there is no `manifest.json`, say so and stop.
2. Call `validate_pack` with the manifest and the content files keyed by their relative path, for example `content/skill.json`. Only the manifest and these content files are sent to the validator.
3. Show the errors and warnings with their paths. Fix each error in the files (use `get_schema` and `search_docs` when a message is unclear), then validate again until there are no errors.
4. Finish with one line: clean or not, and the next step to sign the pack with `aancer-pack sign`.

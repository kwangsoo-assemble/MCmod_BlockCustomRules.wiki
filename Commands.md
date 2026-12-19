# Commands

| Command | Effect |
|---|---|
| `/bcr check` | problems in rule files (file, JSON path, reason) |
| `/bcr rule <block>` | the final rule for that block, and the source that won each field |
| `/bcr get_blocks_from_tags <#tag>` | The final block list of a tag. It is the server tag with every pack and mod-option `groups` override applied. It also shows which files redefined it (replaces or appends). Tag names autocomplete. |
| `/bcr sound names <category>` | sound names per action for that category, and what each resolves to |
| `/bcr sound template <category>` | A `sounds.json` template for that category. It lists names not defined yet, filled with the sound you hear now. |
| `/bcr debug sound [on [radius] [blocks\|all\|blocked] \| off]` | In-world sound debugger. It shows three lines of text at each sound: what, which path, and why. The radius is 32 by default, 64 at most. |
| `/bcr reload` | reload the mod options file (for packs, use F3 + T) |

Replies and debugger text only appear on the screen of the player who ran the command.

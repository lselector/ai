# Wiki file and folder names

Every file and folder name in this repo's wiki, `Raw/`
and `Inbox/` included, uses only letters, digits, `_`
and `-`, plus one `.` before the file extension.

- Never use a space, a quote `'`, a double quote `"`, a
  dot inside the name, `&`, `+`, `(`, `,` or any other
  character.
- Concept, Entity and Dashboard pages: Title Case with
  `_` between words, e.g. `Envelope_Encryption.md`.
- Spell out what the rule forbids: `Node.js` becomes
  `Node_js.md`, `AT&T` becomes `AT_and_T.md`, `AFL++`
  becomes `AFL_plus_plus.md`.
- Link with the file name, `[[Node_js]]`. Keep the
  readable form in the page's `title:` field; the web UI
  shows it.
- Rename a downloaded source to a kebab-case name, e.g.
  `stripe-webhooks-docs.html`, before putting it in
  `Raw/`. Its summary takes the same stem.
- Hidden tool files such as `.gitkeep` and `.obsidian/`
  are exempt.

`python3 ~/.claude/wiki/wiki_tools.py check` reports a
bad name as an error. Full conventions:
`~/.claude/wiki/conventions.md`.

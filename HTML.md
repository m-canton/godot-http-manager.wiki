# Documents

`HTMLDocument` creates a simple HTML document using chain methods. Tags are added in the order they are called.

- `add_doctype()` adds the doctype: `<!DOCTYPE hmtl>`. It should always be called at the beginning.
- `add_comment()` adds a comment: `<!-- My comment -->`
- `add_tag()` adds an inline tag: `<input type="text" value="apple">`.
- `start_tag()` opens a block tag: `<h2>`.
- `close_tag()` closes an open block tag: `</h2>`.
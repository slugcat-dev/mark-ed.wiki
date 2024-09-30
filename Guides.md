## Editor Attributes
To improove accessibility and control certain browser features like spellcheck, you can add HTML attributes to the editor element. Adjust these as you need.

```ini
# Accessibility
role="textbox"
aria-multiline="true"

# Spellcheck and Autocorrect
spellcheck="false"
autocorrect="off"
autocapitalize="off"
```

## Placeholder
`mark-ed` uses a `<div>` element with `contenteditable` under the hood, so there is no native support for adding a placeholder text when the editor is empty, like on a textarea or input. You can fake a placeholder text with some lines of CSS and a `data-placeholder` attribute.

```html
<div id="editor" data-placeholder="Write something..."></div>
```

```css
.md-editor:has(> .md-line:only-child > br:only-child)::before {
  content: attr(data-placeholder);
  position: absolute;
  color: gray;
}
```

## Customizing Keybinds
In this example, we add the functionality to move linse up or down using <kbd>Alt</kbd><kbd>Arrow Up</kbd> and <kbd>Alt</kbd><kbd>Arrow Down</kbd>.

```ts
const editor = new Editor('editor', {
  keymap: {
    'Alt ArrowUp': () => moveLine(true),
    'Alt ArrowDown': () => moveLine(false),
  }
})

function moveLine(up: boolean) {
  const selection = editor.getSelection()
  const startLine = editor.lineAt(selection.start)
  const endLine = editor.lineAt(selection.end)

  if (up) {
    if (startLine.num === 0)
      return
  } else if (endLine.num === editor.lines.length - 1)
    return

  // Move lines
  const lineBefore = editor.line(up ? startLine.num - 1 : endLine.num + 1)
  const linesToMove = editor.lines.slice(startLine.num, endLine.num + 1)

  editor.lines.splice(startLine.num, linesToMove.length)
  editor.lines.splice(startLine.num - (up ? 1 : -1), 0, ...linesToMove)

  // Also move the selection
  if (up) {
    const start = lineBefore.from + (selection.start - startLine.from)
    const end = start + (selection.end - selection.start)

    editor.updateDOM({ start, end })
  } else {
    start = lineBefore.text.length + selection.start + 1
    const end = start + (selection.end - selection.start)

    editor.updateDOM({ start, end })
  }
}
```

## Customizing Markdown parser
Add a rule for the subtext syntax (like Discord uses).

```ts
const editor = new Editor('editor', {
  markdown: {
    lineGrammar: {
      Subtext: {
        regex: /^(?<indent>\s*)(?<mark>-#\s)(?<text>.*)$/,
        replace(match, parser) {
          const indent = match.groups!.indent
          const mark = match.groups!.mark
          const text = parser.parseInline(match.groups!.text)

          return `<span class="md-subtext">${indent}<span class="md-mark">${mark}</span>${text}</span>`
        }
      }
    }
  }
})
```
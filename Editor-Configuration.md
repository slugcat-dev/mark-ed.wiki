```ts
interface EditorConfig {
  content: string
  readonly: boolean
  tabSize: number
  indentWithSpaces: boolean
  hideMarks: boolean
  keymap: Keymap
  markdown: Partial<MarkdownParserConfig>
}
```

| Property | Description | Default Value |
| --- | --- | --- |
| `content` | The content the editor should be initialized with | `''` |
| `readonly` | Whether the editor should be editable or readonly | `false` |
| `tabSize` | How many spaces a tab character `\t` should represent | `2` |
| `indentWithSpaces` | Whether to insert a tab character `\t` or spaces when pressing tab | `false` |
| `hideMarks` | Toggle if Markdown syntax should be hidden when not selected | `false` |
| `keymap` | See [Custom Keybinds](https://github.com/slugcat-dev/mark-ed/wiki/Guides#custom-keybinds) | |
| `markdown` | See [Custom Markdown Rules](https://github.com/slugcat-dev/mark-ed/wiki/Guides#custom-markdown-rules) | |
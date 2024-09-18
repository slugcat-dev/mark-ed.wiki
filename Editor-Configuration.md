## Editor configuration
```ts
interface EditorConfig {
  content: string
  readonly: boolean
  tabSize: number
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
| `hideMarks` | Toggle if Markdown syntax should be hidden when not selected | `true` |
| `keymap` | See [Customizing Keybinds](https://github.com/slugcat-dev/mark-ed/wiki/Guides) | |
| `markdown` | See [Markdown Parser Configuration](https://github.com/slugcat-dev/mark-ed/wiki/Guides) | |
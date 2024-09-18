Welcome to the `mark-ed` wiki!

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

| Property | Description |
| --- | --- |
| `content` | The content the editor should be initialized with |
| `readonly` | Whether the editor should be editable |
| `tabSize` | How many spaces a tab character `\t` should represent |
| `hideMarks` | Toggle if markdown formatting characters should be hidden when not selected, like in Obsidian |
| `keymap` | See [Customizing keybinds] |
| `markdown` | See [Markdown parser configuration]

## Customizing keybinds
***TODO***

## Markdown parser configuration
```ts
export interface MarkdownParserConfig {
  lineGrammar: LineGrammar
  inlineGrammar: InlineGrammar
}
```

***TODO***

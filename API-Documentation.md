## `Editor`
| Property | Description |
| --- | --- |
| `config: EditorConfig` | [Editor Configuration](https://github.com/slugcat-dev/mark-ed/wiki/Editor-Configuration) |
| `content: string` | The content of the editor. |
| `focused: boolean` | Get if the editor is currently focused. |
| `lines: string[]` | The lines that the editor content consists of. If you modify this value, you need to call `editor.updateDOM()` manually. |
| `markdown: MarkdownParser` | The `MarkdownParser` instance the editor uses. |
| `readonly: boolean` | - |
| `root: HTMLElement` | The element on which the editor will be rendered. |

| Method | Description |
| --- | --- |
| `convertIndentation(text: string): string` | Convert the indentation of the lines in a text to spaces or tabs, depending on how the editor is configured. |
| `destroy(): void` | Unregister all event listeners and clean up the editor. |
| `getNodeOffset(target: Node): number` | Get the character offset of a node in the editor. |
| `getSelection(): EditorSelection` | Get the current text selection within the editor.<br>Returns an object with the `start` and `end` positions of the selection, as character offset from the start of the content. |
| `insertAtSelection(text: string): void` | Insert the given text at the cursor position, or replace the currently selected text. |
| `line(num: number): Line` | Get a line by number.<br>Returns an object holding the positions and text of the line. |
| `lineAt(pos: number): Line` | Get the line around a specific position in the content.<br>Returns an object holding the positions and text of the line. |
| `setSelection(selection: Partial<EditorSelection>, collapse?: boolean): void`<br>`setSelection(selection: number): void` | Set the text selection within the editor.<br><br>Param `selection` - An object specifying the new `start` or `end` position.<br>Param `collapse` - If true, collapses the selection to the specified `start` or `end` position, otherwise extends the selection.

| Event | Description |
| --- | --- |

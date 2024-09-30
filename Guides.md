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
<kbd>T</kbd><kbd>O</kbd><kbd>D</kbd><kbd>O</kbd><kbd>Enter</kbd>

## Custom Markdown Rules
`TODO`
## Basic
```css
/* Use your prefered font and size here */
.md-editor {
  padding: 1rem;
  font-size: .875rem;
  font-family: sans-serif;
  line-height: 1.25rem;
}

.md-line {
  position: relative;
}

/* Make marks slightly transparent. You can choose any color you like though */
.md-mark {
  color: color-mix(in srgb, currentcolor, transparent 50%);
}
```

## Using `hideMarks`
This feature automatically hides Markdown syntax where you don't edit, like in Obsidian.

![](https://github.com/user-attachments/assets/33348287-3655-4660-a9f9-400232304fb9)

```css
/* Hide marks, don't use `display: none`, it causes unexpected behaviour */
.md-hidden {
  display: inline-block;
  width: 0;
  height: 0;
  overflow: hidden;
}

/* Don't hide code block marks */
.md-code-block .md-hidden {
  display: initial;
}

/* Hide checkboxes when the checkmark is visible */
.md-task:has(.md-mark:not(.md-hidden)) .md-checkbox {
  display: none;
}
```
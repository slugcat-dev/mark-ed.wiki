## Grammar
Markdown is parsed with two different sets of rules ("grammar"): Line grammar for block types like headings and lists, and inline grammar for, well, inline formatting like emphasis or links.

**Default line grammar:** \
`ThematicBreak`, `ATXHeading`, `CodeBlock`, `BlockQuote`, `TaskList`, `UnorderedList`, `OrderedList`

**Default inline grammar:** \
`Escape`, `Autolink`, `InlineCode`, `URL`, `Email`, `Emphasis`, `StrongEmphasis`, `Underline`, `Strikethrough`

## Disable Rules
You can disable any rule you don't like by using `disableRule`.

```ts
import { Editor, disableRule } from '@slugcat-dev/mark-ed'

const editor = new Editor('my-editor', {
  // Disable code blocks and inline code
  markdown: {
    lineGrammar: {
      CodeBlock: disableRule
    },
    inlineGrammar: {
      InlineCode: disableRule
    }
  }
})
```

## Add Custom Rules
> [!CAUTION]
> You must configure the markdown parser in a way that it always returns the same text that was fed into it. Text may be wrapped in HTML elements, but if you remove or add text, the editor will not correctly rerender and parts of the content will be lost.
> 
> <details>
> <summary>Example</summary>
> 
> **Input text:** \
> `- This is a list item`
> 
> **Output text:** \
> ❌ `<span class="md-list">• This is a list item</span>` \
> ✅ `<span class="md-list"><span class="md-mark">- </span>This is a list item</span>`
> 
> If you want to render a `•` in place of `- `, you can use the [mark hiding](https://github.com/slugcat-dev/mark-ed/wiki/Styling#using-hidemarks) feature in combination with CSS `::before`.
> </details>
> 
> This doesn't apply if you want to use the markdown parser as standalone.

#### `ReplaceRule` / `RegexReplaceRule`
**TODO**

#### `DelimiterRule`
A delimiter rule can only be used in inline grammar. In combination with the `formatInline` function, any text between a pair of the specified delimiter can be wrapped with a HTML tag.

- `delimter` is a string of allowed delimiter characters
- `length` is the amout of delimiter characters

```ts
import { Editor, formatInline } from '@slugcat-dev/mark-ed'

const editor = new Editor('my-editor', {
  inlineGrammar: {
    // Format x^2^ as x²
    Superscript: {
      delimiter: '^',
      length: 1,
      replace: formatInline('sup')
    },

    // Highlight ==text== or !!text!!
    Highlight: {
      delimiter: '=!',
      length: 2,
      replace: formatInline('span class="md-highlight"')
    }
  }
})
```

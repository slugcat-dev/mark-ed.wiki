## Installation
For users working with a bundler (like Vite), start by installing the package from npm:

```sh
npm install @slugcat-dev/mark-ed
```

If you are hosting a static site, you can skip this step and include the package via a CDN like [unpkg](https://unpkg.com/) or [jsDelivr](https://www.jsdelivr.com/) instead.

## Set Up the HTML Structure
```html
<!-- This is the element on which the editor will be rendered -->
<div id="my-editor"></div>

<!-- Code goes here -->
<script type="module">...</script>
```

## Import the Editor
```ts
// Import the installed npm package
import { Editor } from '@slugcat-dev/mark-ed'

// Import from unpkg
import { Editor } from 'https://unpkg.com/@slugcat-dev/mark-ed@latest'
```

## Create an Editor Instance
After importing, initialize a new `Editor` instance. You can pass either the editor element's ID or a direct reference as the first argument. Optionally, you can provide additional configuration options as the second argument. For more details, see [Editor Configuration](https://github.com/slugcat-dev/mark-ed/wiki/Editor-Configuration).

```ts
const editor = new Editor('my-editor', {
  // Optional editor configuration
  content: 'Hello, `mark-ed`!',
  tabSize: 2,
  hideMarks: true
})
```

Access the content of the editor with `editor.content` and add event listeners to `editor.root`. Refer to the API Documentation for additional information. You can also take a look at the code for the demo in the [`dev`](https://github.com/slugcat-dev/mark-ed/tree/main/dev) directory.
## Installation
For users working with a bundler (like Vite), start by installing the package from npm:

```sh
npm install @slugcat-dev/mark-ed
```

If you are hosting a static site, you can skip this step and include the package via a CDN like [jsDelivr](https://www.jsdelivr.com/) or [unpkg](https://unpkg.com/) instead.

## Usage
First, set up the HTML structure with an element on which the editor will be rendered, and a script tag with `type="module"` for the code. Import the package with the correct code for your setup.

```html
<div id="my-editor"></div>
<script type="module">...</script>
```

```ts
// Import the installed npm package
import { Editor } from '@slugcat-dev/mark-ed'

// Import from jsDelivr
import { Editor } from 'https://esm.run/@slugcat-dev/mark-ed'

// Your editor code will go here
```

After importing, initialize a new `Editor` instance. You can pass either the editor element's ID or a direct reference as the first argument. Optionally, you can provide additional configuration options as the second argument. For more details, see [Editor Configuration](https://github.com/slugcat-dev/mark-ed/wiki/Editor-Configuration).

```ts
const editor = new Editor('my-editor', {
  // Optional editor configuration
  content: 'Hello, `mark-ed`!',
  tabSize: 4
})
```

Access the content of the editor with `editor.content` and add event listeners to `editor.root`. Refer to the API Documentation for additional information. You can also take a look at the code for the demo in the [`dev`](https://github.com/slugcat-dev/mark-ed/tree/main/dev) directory.
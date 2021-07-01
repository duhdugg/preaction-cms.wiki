After running `yarn build`, `yarn dev-client`, or `yarn init-client` for the first time, a copy of `src/style/custom.template.js` will be created at `src/style/custom.js`. You can edit this file to import your own css or scss files.

By default, the file looks like this:

```javascript
const ssr = typeof window === 'undefined'
if (!ssr) {
  // import("./custom.scss")
}
```

You can use dynamic imports to any css or scss file. To ensure that server-side rendering works, you should only import when the window global is not undefined.

If you would like to replace the default Bootstrap or Quill themes with your own version, you will need to edit `src/style/base.js` instead.

Once your edits have been made, rebuild the client with `yarn build`.

### Path-Specific Styles

The `body` element will always have a class which reflects the current path. For example, navigating to /foobar/one/ will give the `body` element a class of `path-foobar-one-`. You can use this to create page-specific styles.

### Example

You can use wildcard attribute selectors to apply styles to a path, and all of its subpaths. Let's say you want a grey background for all pages under `/foobar/`. This may include `/foobar/`, `/foobar/one/`, `/foobar/one/alpha/`, `/foobar/two/`, etc.

Your `src/style/index.js` file may look like this:

```javascript
const ssr = typeof window === 'undefined'
if (!ssr) {
  import('./foobar-pages.scss')
}
```

In this example, we create a new file at `src/style/foobar-pages.scss`, which looks like this:

```css
body[className*='path-foobar-'] {
  a {
    font-weight: bold;
  }
}
```

In the example above, every page under the `/foobar/` path will have bold links.

### Favicon

To add a favicon, you should put your icon files at `public/icon/icon.svg` and `public/icon/icon.png`. If both are present, the svg will be preferred by browsers which support it. You will need to run `yarn build` after updating these icon files.

### Tracking Changes

You may wish to remove or modify `src/style/.gitignore` and/or `public/icon/.gitignore` in your fork or local branch after customizing the style or icon.

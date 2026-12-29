# SVG stylizer

[![QA](https://github.com/Sweetchuck/npm-svg-stylizer/actions/workflows/qa.yml/badge.svg?branch=1.x)](https://github.com/Sweetchuck/npm-svg-stylizer/actions/workflows/qa.yml)
[![codecov](https://codecov.io/gh/Sweetchuck/npm-svg-stylizer/branch/1.x/graph/badge.svg?token=HSF16OGPyr)](https://app.codecov.io/gh/Sweetchuck/npm-svg-stylizer/branch/1.x)

Add CSS to an SVG in Node.js. The methods below return the same stylizer so
you can chain them. Call `toSvgString()` to get the resulting XML.

## Style an SVG string

The published package uses both ES module imports and CommonJS calls. This
example uses esbuild to bundle them for Node.js.

```sh
npm install svg-stylizer
npm install --save-dev esbuild
```

Save this as `style.js`.

```js
import SvgStylizer from 'svg-stylizer';

const icon = '<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 10 10"><circle cx="5" cy="5" r="4"/></svg>';
const result = new SvgStylizer()
    .initFromString(icon)
    .addCssString('circle { fill: navy; }')
    .addCssString('circle { fill: white; }', { media: 'print' })
    .toSvgString();

console.log(result);
```

```sh
npx esbuild style.js --bundle --platform=node --outfile=style.cjs
node style.cjs
```

The output contains the circle and two `<style>` elements. Rules with the
same attributes are appended to the same style element. Here the second
rule has a `media="print"` attribute, so it gets a separate element.

## Replace styles using files

To read `icon.svg` and `theme.css` from the current directory, replace the
contents of `style.js` with the following code and run the same two commands.

```js
import { writeFileSync } from 'node:fs';
import SvgStylizer from 'svg-stylizer';

const result = new SvgStylizer()
    .initFromFile('icon.svg')
    .removeAllStyleElement()
    .addCssFile('theme.css')
    .toSvgString();

writeFileSync('styled.svg', result, 'utf8');
```

`removeAllStyleElement()` removes style elements that are direct children
of the SVG root. Inline `style` attributes and nested style elements remain.
Omit this call to keep the existing styles.

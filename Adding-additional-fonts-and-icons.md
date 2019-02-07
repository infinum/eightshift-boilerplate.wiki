Fonts can be added in several ways.

For instance, say you want to include icons from [icomoon.io](https://icomoon.io/). You select your icons and download the font pack. Be sure to prefix your icons with `icon-` and select the `Generate preprocessor variables for` and select `Sass`.
You'd then place the font files (`woff`, `eot`, `svg` and `ttf`) inside the `fonts` folder, alongside `selection.json`, and in the `index.js`, located inside the fonts folder, you'd include them like

```js
import './font-name.eot';
import './font-name.svg';
import './font-name.ttf';
import './font-name.woff';
```

Since the `index.js` in included in your `application.js` like

```js
// Load images
import './images';
```

Following the instructions [here](https://github.com/infinum/wp-boilerplate/tree/master/wp-content/themes/inf_theme/skin/assets/styles/components/icons/), add css classes to `_class-names.scss` and change for example `.icon--refresh:before` to `.icon--refresh::before`. Then, add variable names from `variables.scss` to `_variables.scss` and change double quotes to single quotes.

The fonts will be handled by the Webpack and you'll be able to use them in your `scss` files.

Since the `postcss.config.js` is already set up to watch the `fonts` folder, you don't need to modify it. [Font magician](https://github.com/jonathantneal/postcss-font-magician) takes care of fonts for you.

### Google fonts

Loading google fonts using `postcss.config.js` is easy. In the `plugins` part just use `foundries: ['google']` and specify the `variants` to use. For instance, if you want to use Open Sans font you'd add:

```js
const plugins = [
  autoPrefixer,
  postcssFontMagician({
    hosted: [fontsPath],
    variants: {
      'Open Sans': {
        400: [],
        600: [],
        700: [],
        800: []
      }
    },
    foundries: ['google'],
  }),
  cssMqpacker,
];
```

Simple as that.

**Note:** Font magician still doesn't support font variants (Latin-Ext, Cyrillic etc.), so if you need to use those, it's better to download those fonts and then just place them in the `/fonts` folder and include them rather than using google fonts or other foundries.

### Google fonts & custom fonts?

Another option that you can use is having google hosted font and a font that you included. The included font should be imported in the `fonts.js` the same way icons are (so that the fonts are included in the `public` folder when you run `run npm build`). 

The only difference in the `postcss.config.js` is that you need to add `custom` imported font and specify the foundry to be `google` and `custom` like

```js
const publicFontsPath = `/wp-content/themes/${themeName}/skin/public/fonts`;

const plugins = [
  autoPrefixer,
  postcssFontMagician({
    custom: {
      CustomFontName: {
        variants: {
          normal: {
            400: {
              url: {
                eot: `${publicFontsPath}/CustomFontName.eot`,
                svg: `${publicFontsPath}/CustomFontName.svg`,
                ttf: `${publicFontsPath}/CustomFontName.ttf`,
                woff: `${publicFontsPath}/CustomFontName.woff`,
                woff2: `${publicFontsPath}/CustomFontName.woff2`,
              },
            },
          },
        },
      },
    },
    hosted: [fontsPath],
    variants: {
      'Open Sans': {
        400: [],
        600: [],
        700: [],
        800: []
      }
    },
    foundries: ['google', 'custom'],
  }),
  cssMqpacker,
];
```

You can then use the custom font in your `.scss` files as `CustomFontName`.

#### Note.
Font stretch variations (eg. condensed or wide) need to be added as a separate font with their own font style (eg. normal or italic) and their own font weight (400, 700 etc.)
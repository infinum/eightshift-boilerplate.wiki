Here's all you need to know to setup [Visual Studio Code](https://code.visualstudio.com/) for working with WP Boilerplate.

## General

It's recommended that you have website's root folder (usually `public_html`) opened as the root folder in your VSCode workspace when working with WP Boilerplate.

## Linting

### phpcs

You need to add this to your `User Settings` (if you're using different standards, you can add it to `Workspace Settings` too).

When your **Workspace root folder** is `wp-content/themes/YOUR_THEME`
```
"phpcs.enable": true,
"phpcs.standard": "Infinum",
```

When your **Workspace root folder** is `public_html`
```
"phpcs.enable": true,
"phpcs.autoConfigSearch": false,
"phpcs.standard": "Infinum",
"phpcs.composerJsonPath": "wp-content/themes/YOUR_THEME/composer.json"
```

Note the `YOUR_THEME_FOLDER` on the last line, replace this with your actual folder name.



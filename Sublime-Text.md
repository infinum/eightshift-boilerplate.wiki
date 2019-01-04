Here's all you need to know to set up [Sublime Text 3](https://code.visualstudio.com/) for working with WP Boilerplate.

## General

It's recommended that you open the project with `composer.json` and `phpcs.xml.dist` as your root in the editor, so that the automatic linting works with the settings provided below.

## Linting

First, install the [SublimeLinter](http://www.sublimelinter.com/) and then [SublimeLinter-phpcs](https://github.com/SublimeLinter/SublimeLinter-phpcs/).

From the command palette, select `Preferences: SublimeLinter Settings - User` and set it up like the example below:

```json
{
  "debug": true,
  "delay": 0.25,
  "gutter_theme": "Circle",
  "lint_mode": "background",
  "linters": {
      "eslint": {
          "disable": false,
          "args": [],
          "excludes": []
      },
      "phpcs": {
          "disable": false,
          "args": [],
          "excludes": [],
          "standard": "$folder/phpcs.xml.dist"
      }
  },
  "no_column_highlights_line": false,
  "paths": {
      "linux": [],
      "osx": [
          "/usr/local/Cellar/php/7.2.10/bin/php",
          "${project}/vendor/bin/"
      ],
      "windows": []
  },
  "show_marks_in_minimap": true,
  "syntax_map": {
      "html (django)": "html",
      "html (rails)": "html",
      "html 5": "html",
      "javascript (babel)": "javascript",
      "magicpython": "python",
      "php": "html",
      "python django": "python",
      "pythonimproved": "python",
      "Ruby on Rails": "ruby"
  }
}
```

The osx paths should be modified to reflect your installed php paths (in the example above it's `/usr/local/Cellar/php/7.2.10/bin/php`).
The `$folder` reflects the currently opened folder in your Sublime editor.

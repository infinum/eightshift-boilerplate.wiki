# Setup the project

Setting up WordPress Boilerplate is easy, but requires a few prerequisites to be met. You need to have:

1. [Node.js](https://nodejs.org/en/)
2. [Composer](https://getcomposer.org/)

Open up the terminal and position yourself in `wp-content/themes` folder inside your WordPress installation. From there just run:

```sh
npx create-wp-theme
```

This will trigger interactive installation process that will ask you for your theme name and local development URL. From theme name the script will generate: package name, base theme namespace and theme prefix. Local development URL will be used for BrowserSync.

You will need to confirm generated theme info to continue to final installation step.

Final step is the initial build step that will install all composer and node dependancies, create initial `manifest.json` file and build the initial autoloader classmap


To start developing your new theme just navigate to the theme folder with terminal and run:

```sh
npm start
```

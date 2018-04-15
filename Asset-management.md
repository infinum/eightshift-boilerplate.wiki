We're using [Webpack](https://webpack.js.org/) to bundle our assets. The structure of the `assets` folder looks like this

```
 assets  
    └───fonts
    └───images
    └───scripts
    └───styles
    │   application-admin.js
    │   application.js
```

`application.js` is the entry point for assets that will be used on the front-end, while `application-admin.js` is the entry point for the assets that will be used on the back-end.

Every folder holds `.js` files where the assets are imported. This is all made in a way that Webpack will be able to do its magic.

Once you finish with development be sure to `build` your assets using

```sh
npm run build
```

And use `public`
 folder to use your assets (images, JavaScript etc.) with WordPress theme.

### Note on JavaScript files

The practice that we follow when writing JavaScript code is called component based development. The code is separated in modules that are DOM agnostic and can be reused based on what and where you need to use them.

Of course you can write JS in any way you like.
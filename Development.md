Once the setup is completed, you can start developing by typing 

```sh
npm start
```

This will run the BrowserSync on port `3000` (and open your browser on `http://localhost:3000`). Every time you make changes to `css` or `js` the browser will reload. It also has added bonus of developing across the devices. You can access your WordPress page by going to 

```
YOUR.IP.ADDRESS.NUMBER:3000
```

on your tablet or mobile phone.

We included linters and coding standards that you can use to check the code validity.

We are using [Infinum's coding standards for WordPress](https://github.com/infinum/coding-standards-wp) (`phpcs.xml.dist`), as well as [JS linters](https://github.com/infinum/js-linters) created by Infinum's JS team for JavaScript linting and [style lint configuration](https://github.com/infinum/stylelint-config) that we use for css.
You can modify those to your liking by either changing the `phpcs.xml.dist` or by changing the package in the `package.json`, and adding your definitions in `.stylelintrc` and `.eslintrc`.

### Note on autoloading

We are following WordPress naming standards when it comes to naming classes. That means that the one file should hold only one class definition and should be named with `class-` prefix. Due to that fact, every time you create a new class, or add a new subnamespace, you should run

```sh
composer -o dump-autoload
```

So that composer can create a class map that will be used for autoloading. The same applies if you create an interface or a trait.

#### Adding paths to autoloader
If you want to add additional paths for the autoloading process (eg. another custom theme or a custom plugin) you must edit `composer.json` file and add new paths like so:
```json
  "autoload": {
    "classmap": [
      "wp-content/themes/custom-theme/",
      "wp-content/plugins/custom-plugin/"
    ]
  },
```

### Regarding namespaces

Each folder constitutes a namespace, except template parts, page templates, languages, and assets. Since WordPress is written procedurally, you cannot write everything in OOP. But the logic that we followed is that everything related to the admin part of the theme should be in the `/admin` folder, everything that is related to the frontend is inside the `/theme` folder, and there are some general helpers inside `/helpers`folder that can help you while developing a theme.

### Project config and environment variables

When working on a client project we are always working with multiple environments - `development`, `staging`, `production` for instance. This is why we included a `wp-project-config.php` that will add some optimizations in the WordPress behavior. This can be modified to suit your needs.

The global environment variable `INF_ENV` (which changes when you rename your theme), is used to specify which environment you are currently on. This variable is therefore added in your `wp-config.php` manually (`wp-config.php` is never committed since it can hold sensitive data - database name, username, and password).

Ideally, this information should never be hardcoded but added as a global environment variable (AWS has this ability on their EC2 instances - [read more](https://docs.aws.amazon.com/opsworks/latest/userguide/apps-environment-vars.html#apps-environment-vars-php)).

If you run an Apache server, and your server configuration has `AllowOverrides` with `.htaccess`, you must enable `mod_env` in Apache to be able to set the global environment variables.

Nginx doesn't manage your backend processes as Apache does, so it can't affect their environments. Instead, you should config either `php-fpm`, or `php-cgi`, relying what runs php on your server.

**php-cgi**

```
...
env[APP_ENV] = production
...
```

**php-fpm**

```
location / {
    ...
    fastcgi_param APP_ENV production; 
    ...
}
```
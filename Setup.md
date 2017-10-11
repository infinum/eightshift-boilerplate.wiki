# Setup the project

There are two ways of setting the WordPress project using wp-boilerplate:

[Using it on existing project](#existing-project)

[Using it on a new project](#new-project)

In both cases, the boilerplate should work in any development environment. We at Infinum are using [MAMP](https://www.mamp.info/en/) and [VVV](https://github.com/Varying-Vagrant-Vagrants/VVV), but you can use it with XAMPP, WAMP, Laravel Valet or Docker (even though we don't recommend using Docker since it is a bit of an overkill to use with WordPress).

You can use the boilerplate on your existing project by cloning the `wp-boilerplate` [git repo](https://github.com/infinum/wp-boilerplate) in the root of your project. You'll get the `wp-content` folder that has a theme inside called `theme_name`. Once you have cloned it you need to replace the default name with your own in these files:

* `theme_name` - theme folder
* `webpack.config.js` - in `themeName` variable
* `postcss.config.js` - in `themeName` variable
* `.gitignore`
* `.eslintignore`
* `package.json` - project name

### [Existing project](#existing-project)
If you clone it in the existing project, you'll get `wp-boilerplate` folder with the contents which you have to replace the name of, as described above.

We are using BrowserSync to sync assets cross-device. To set it up go to `webpack.config.js` and set `proxyUrl` variable to service you are using to show WordPress. So if your local development url is

~~~sh
dev.wordpress.com
~~~

the `proxyUrl` variable will be

~~~js
const proxyUrl = 'dev.wordpress.com';
~~~

After replacing the theme name and setting the `proxyUrl`, you'll have to run

~~~sh
composer install
~~~

and then

~~~sh
npm install
~~~

This will install the necessary php and js modules that will help you with the development. 

After that running

~~~sh
npm start
~~~

will start the development server on `http://localhost:3000`. Every time you save `php`, `js` or `css` file, the browser will reload. The great thing about `BrowserSync` is that it gives you the IP address that you can use on you handheld devices to do the development on.

### [New project](#new-project)

The boilerplate contains the build scripts that will set up the WordPress for you, since it has [wp-cli](http://wp-cli.org/) commands included.
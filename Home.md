## :school_satchel: Requirements

1. [Node.js](https://nodejs.org/en/)
2. [Composer](https://getcomposer.org/)

## :rocket: Quick start 
Let's create a new project! Follow [this link](https://github.com/infinum/eightshift-boilerplate/wiki) to see how it is done.

Navigate to your WordPress theme/plugin folder and run the following command:

```
npx create-wp-project
```

Script will prompt you for theme name and local development url (used for BrowserSync) and install a new theme:

![](https://raw.githubusercontent.com/infinum/eightshift-frontend-libs/develop/package/setup.gif)

After the script is finished, you can activate the project through WP Admin Dashboard. 

To start developing run this command from projects root folder:
```
npm start
```

Welcome to the WordPress Boilerplate by Infinum wiki!

The Infinum's WordPress Boilerplate is an easy way to kickstart your WordPress development using modern programming practices. WordPress Boilerplate is imagined as a barebones theme and is heavily developer oriented.

We wanted to utilize all the advantages of the best PHP practices, which is why we used namespacing to ensure avoiding any possible class, method and function clashes in the global namespace. We also implemented the autoloader which means you no longer need to manually require your classes. Just instantiate them and the autoloader will take care of the rest. With the added performance boost.

We also used Webpack to bundle all the assets (images, JavaScript, fonts and Sass files). This will introduce you to the concepts of modern JavaScript development. Besides all the advantages that Webpack offers (Browsersync plugin that makes cross-device development super easy), it enables you to use all the interesting ES6 features (arrow functions, classes, exports etc.).

There are other added bonuses that you can explore by reading the readme of the project.

This is the in-depth documentation on how to run and modify the WordPress Boilerplate code.
The intended usage of this Boilerplate is to introduce modern front-end development tools to WordPress as a scalable platform for custom theme development.

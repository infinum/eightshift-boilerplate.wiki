Adding static images is also easy. Add you images in the `/assets/images` folder, preferably following some logical structure, and then include them in the `images.js` file

```js
import './logo.svg';

// Browser icons.
import './browsers/chrome.png';
import './browsers/edge.png';
import './browsers/firefox.png';
import './browsers/opera.png';
import './browsers/safari.png';

// Favicons.
// import './favicons/52.png';
// import './favicons/70.png';
// import './favicons/72.png';
// import './favicons/114.png';
// import './favicons/144.png';
// import './favicons/150.png';
// import './favicons/152.png';
// import './favicons/180.png';
// import './favicons/192.png';
// import './favicons/310.png';
// import './favicons/310x150.png';
```

Webpack will handle the rest.

The use them in your code like

```php
$header_logo_src = INF_IMAGE_URL . 'logo.svg';
```

or 

```php
$blog_name = get_bloginfo( 'name' );
$blog_description = get_bloginfo( 'description' );

$image_description = "{$blog_name} - {$blog_description}";

<img class="header__logo-img" src="<?php echo esc_url( INF_IMAGE_URL . 'logo.svg' ); ?>" title="<?php echo esc_attr( $image_description ); ?>" alt="<?php echo esc_attr( $image_description ); ?>" />
```

or in your `scss` like

```scss
.login h1 a { /* stylelint-disable-line selector-no-type */
  background-image: url('/wp-content/themes/init_theme_name/skin/public/images/logo.svg');
  background-repeat: no-repeat;
  background-position: top center;
  background-size: 80%;
  width: 100%;
  height: 37px;
  margin: 0 auto 15px;
}
```
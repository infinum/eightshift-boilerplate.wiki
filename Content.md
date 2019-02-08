## Custom excerpt length
To customize the word limit of the excerpt there is a `get_excerpt()` function in `Excerpt` class inside the `theme/utils/class-excerpt.php'. It accepts two arguments: source excerpt string and word limit. If source excerpt is longer than the limit ellipsis will be added at the end of an excerpt output.
```
use Inf_Theme\Theme\Utils\Excerpt;

$post_excerpt = Excerpt::get_excerpt( get_the_excerpt(), 20 );
```

## Static images
To display static images (like logos or placeholders) there is a helper function to retrieve specific asset.
It is part of the `General_Helper` class and to use it we first need to register a static image.

Static images should be located inside the `skin/assets/images` directory and imported via `index.js`. That way we are registering them inside the `manifest.json` file that will be read by `get_manifest_assets_data()` function.
Example:
File structure of `assets/images` folder
```
assets  
  └───images
        └───logo.svg
        └───index.js
```

Inside the `index.js` file.
```
import './logo.svg';
```

Retrieving the static image inside the `.php` template
```
use Inf_Theme\Helpers\General_Helper;

$logo = General_Helper::get_manifest_assets_data( 'images/logo.svg' );

<img src="<?php echo esc_url( $logo_img ); ?>"/>
```


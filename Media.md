## Wrap embedded video
with a span to give it responsiveness via css.
```
$this->loader->add_action( 'embed_oembed_html', $media, 'wrap_responsive_oembed_filter', 10, 4 );

/**
  * Wrap utility class arround iframe to enable responsive
  *
  * @param  string $html   Iframe html to wrap around.
  * @return string Wrapped Iframe with a utility class.
  *
  * @since 1.0.0
  */
public function wrap_responsive_oembed_filter( $html ) {
  return '<span class="iframe u__embed-video-responsive">' . $html . '</span>';
}
```

## Add new image size
WordPress will resize every uploaded image to its default sizes, and any additional size that is registered.
Define your image size name, width, height and set if an image will be cropped to specified dimensions in `admin/class-media.php`
```
  /**
   * Create new image sizes
   *
   * @since 1.0.0
   */
  public function add_custom_image_sizes() {
    add_image_size( 'listing', 570, 320, true );
    add_image_size( 'full', 1920, 1080, false );
  }
```
Make sure that `add_custom_image_sizes()` function is hooked in `includes/class-main.php`

## Image helper functions
To securely get an image from a post or an array, utilize `get_post_image()` and `get_image_from_array()` functions. They are located in `Images` class inside the `theme/utils/class-images.php`

Function `get_post_image` takes 3 arguments: valid image size, optional ID of the post and optional fallback image in case intended image cannot be found.

Function `get_image_from_array` takes 2 arguments: valid image size, image array.

Example of usage of these functions:
```
use Inf_Theme\Theme\Utils\Images;

$current_post_image = Images::get_post_image( 'thumbnail' );
$specific_post_image = Images::get_post_image( 'medium', $post->ID, $fallback_image );
$image_from_array = Images::get_image_from_array( 'large', $array );
```


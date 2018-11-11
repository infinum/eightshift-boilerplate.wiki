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
## Remove plugin bloat
Dequeue assets from plugins that unnecessarily load them on each page, even tho they are used only on one or two pages. (looking at you [Contact Form 7](https://wordpress.org/plugins/contact-form-7/)

### Short version:
1. Create a new class with `dequeue_plugin_on()` function
2. Create a new plugin specific function that wraps `dequeue_plugin_on()`
3. Hook that plugin specific function to `wp_print_scripts` and `wp_print_styles` actions with >100 priority

### Detailed version:

First you need a new `class` (goes into YOURTHEMENAME/admin) with a single function:

```
  /**
   * Used for dequing assets (scripts & styles) of a plugin (identified by $plugin_slug) based on the
   * $should_we_dequeue_here() function.
   *
   * How to use this:
   * ---
   * 1. Create a new function that wraps $this->dequeue_plugin_on
   * 2. Write a anonymouse $should_we_dequeue_here check (returns bool)
   * 3. Hook it to 'wp_print_scripts' and 'wp_print_styles' actions with high priority (>100)
   *
   * @param string   $plugin_slug             Plugin's slug (for example 'contact-form-7').
   * @param function $should_we_dequeue_here  Logic for choosing pages where dequeueing is needed. Should return
   *                                          false for pages where we want to keep the scripts / styles.
   * @return void
   */
  protected function dequeue_plugin_on( string $plugin_slug, $should_we_dequeue_here ) {

    if ( $should_we_dequeue_here() ) {

      if ( current_action() === 'wp_print_scripts' ) {
        global $wp_scripts;

        foreach ( $wp_scripts->queue as $script ) {

          if ( strpos( $wp_scripts->registered[ $script ]->src, "/plugins/$plugin_slug/" ) !== false ) {
            wp_dequeue_script( $script );
          }
        }
      } elseif ( current_action() === 'wp_print_styles' ) {
        global $wp_styles;

        foreach ( $wp_styles->queue as $style ) {

          if ( strpos( $wp_styles->registered[ $style ]->src, "/plugins/$plugin_slug/" ) !== false ) {
            wp_dequeue_style( $style );
          }
        }
      }
    }

  }
```

Then you create any number of new functions (1 / plugin) that will define where to dequeue and where to keep plugin's assets.

For example, here's a **function that dequeues Contact Form 7's assets** on all pages expect the one with `post_id === 6`:

``` 
  /**
   * Dequeues Contact Form 7 assets on pages defined by the login in the anonymous callback func.
   *
   * Must be hooked to either wp_print_scripts or wp_print_styles (with high priority)
   *
   * @return void
   */
  public function dequeue_contact_form_7() {
    $this->dequeue_plugin_on( 'contact-form-7', function() {
      if ( get_the_ID() !== 6 ) {
        return false;
      }

      return true;
    } );
  }
```

Now all you need to do is add the new plugin specific function to `wp_print_scripts` & `wp_print_styles` hooks with a large priority (so it runs after everything else). (In the example, `$dequeuer` holds the object of the class that has the method `dequeue_plugin_on()` )

```
$this->loader->add_filter( 'wp_print_scripts', $dequeuer, 'dequeue_contact_form_7', 999, 0 );
$this->loader->add_filter( 'wp_print_styles', $dequeuer, 'dequeue_contact_form_7', 999, 0 );
```

Once you have the class in place, you can repeat steps #2 and #3 for any other plugin that properly enqueues assets.
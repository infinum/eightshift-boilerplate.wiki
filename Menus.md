## Remove items from admin sidemenu
```
$this->loader->add_action( 'admin_menu', $admin_menus, 'remove_sub_menus' );

/**
  * Remove some menu links
  *
  * This method removes menus from the admin side.
  *
  * @since 1.0.0
  */
public function remove_sub_menus() {
  remove_menu_page( 'edit-comments.php' );

  if ( current_user_can( 'editor' ) ) {
    remove_submenu_page( 'themes.php', 'themes.php' );

    global $submenu;
    unset( $submenu['themes.php'][6] );
  }
}
```

## Add new menu positions
Register new menu positions in `admin/menu/class-menu.php` inside `get_menu_positions()` function. Menu location needs to have an identifier and a display name.
```
/**
   * Return all menu poistions
   *
   * @return array Of menu positions with name and slug.
   *
   * @since 1.0.0
   */
public function get_menu_positions() {
  return array(
    'header_nav' => esc_html__( 'Header Menu', 'text-domain' ),
    'footer_nav' => esc_html__( 'Footer Menu', 'text-domain' ),
  );
}
```

Display a specific menu
```
echo esc_html( $menu->bem_menu( 'header_nav', 'menu-class', 'menu-class-modifier' ) );
```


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


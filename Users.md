## Change editors permissions
Or any other role.
```
$this->loader->add_action( 'admin_init', $users, 'edit_editors_capabilities' );

/**
  * Change editors permissions
  *
  * This method is also optional but requested frequently by clients
  * so we included it in. It will check if the editor role has the capabilities
  * to edit theme options in Appearance submenus or custom theme options made with Advanced Custom Fields plugin, 
  * and if it doesn't have it, it will add it.
  *
  * @since 1.0.0
  */
public function edit_editors_capabilities() {
  $role_object_editor = get_role( 'editor' );
  if ( ! $role_object_editor->has_cap( 'edit_theme_options' ) ) {
      $role_object_editor->add_cap( 'edit_theme_options' );
  }
}
```
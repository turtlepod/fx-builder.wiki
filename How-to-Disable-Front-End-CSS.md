To disable front end css, you can add this code in your plugin or theme functions.php:

```
add_filter( 'fx_builder_css', '__return_false' );
```
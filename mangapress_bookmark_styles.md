### Description
Filter for modifying default array of CSS styles to be used by the Manga+Press bookmarking service.

### Usage:
```php
<?php
function myplugin_bookmark_styles($styles)
{
    $styles = array(
        'width'            => '300px',
        'z-index'          => 9999,
        'border'           => '1px solid black',
        'background-color' => '#fff',
        'position'         => 'absolute',
        'padding'          => '5px',
        'left'             => '50%',
        'margin-left'      => '-150px'
    );

    return $styles;
}
add_filter('mangapress_bookmark_styles', 'myplugin_bookmark_styles');
?>
```

### Parameters:
* `$styles` (array)(optional): Array of CSS styles to override defaults.
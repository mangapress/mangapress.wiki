## Description
Ends a Latest Comic loop. See [mangapress_start_latest_comic()](mangapress_start_latest_comic).

## Usage
```php
<?php    
    mangapress_start_latest_comic();

    if (have_posts()) :
        while (have_posts()) : the_post(); ?>

        <!-- loop markup -->

        <?php endwhile;
    endif;

    mangapress_end_latest_comic();
```

## Parameters
None
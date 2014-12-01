## Overview
Manga+Press comes with its own child-themes based off the WordPress themes TwentyEleven through TwentyFourteen. These themes live in the `mangapress\themes` directory (under `plugins`). The templates that Manga+Press uses can be found under `/comics` subdirectory of each child-theme. Manga+Press can also make use of the basic WordPress templates if the Manga+Press templates aren't available in the selected theme. More on WordPress templates here.

## Customizing a Third-Party Theme
This example uses [Customizr](http://themesandco.com/customizr), one of the popular free themes available on WordPress.org. The example child-theme used can be downloaded [[here](http://www.manga-press.com/uploads/2014/11/mp-customizr.tar.gz)]

1. In Manga+Press options, check that the "Use Theme Template" option is enabled.

2. We start by creating a child-theme &mdash; in this case, we're using Customizr. We'll call the new theme's directory `mp-customizr`

3. Create a `style.css` file inside the `mp-customizr` directory.

4. At the top of the `style.css` file, add the following theme header:
	```
	/*
	Theme Name: Manga+Press-supported Child-theme for Customizr
	Theme URI: http://www.manga-press.com
	Description: A child-theme for Customizr that includes Manga+Press support
	Version: 1.0
	Author: Jess Green
	Author URI: http://www.jes.gs/
	Template: customizr
	Tags: comics, comic theme, manga press, webcomics, online comics, customizr
	*/
	```
5. Navigate to `Appearance > Themes` in the WordPress Admin. You should see the new child-theme listed with the available themes. Go ahead and activate the theme.

6. Inside your child-theme, create a `single-comic.php` file. Open `index.php` inside the `customizr` directory, and then copy the contents of `customizr\index.php` to `single-comic.php`.

7. Add the following lines of code to `single-comic.php` below line 38 (line 38 should be: `<?php do_action('__loop') ?>`)
    ```
    <?php mangapress_comic_navigation(); ?>
    <?php the_post_thumbnail(); ?>
    ```

8. Save the file, then view one of the comic pages on the frontend of your website. Your comic posts should be integrated with the Customizr theme.

### Some Common Pitfals
A list of available Manga+Press Template Tags

## Conditional Template Tags
* `is_comic()`: Returns true is post contains a comic. Used to detect comic posts from regular posts.
* `is_comic_page()`: Returns true if page is the Latest Comic Page.
* `is_comic_archive_page()`: Returns true if page is the Comic Archives Page.

## Template Tags
* [`mangapress_comic_navigation()`](mangapress_comic_navigation): Comic navigation function. Used for outputting comic navigation in posts.
* [`mangapress_start_latest_comic()`](mangapress_start_latest_comic): Starts the Latest Comic loop (v2.9)
* [`mangapress_end_latest_comic()`](mangapress_end_latest_comic): Ends the Latest Comic loop (v2.9)
* [`mangapress_get_calendar()`](mangapress_get_calendar): Displays a calendar similar to the WordPress post calendar tied to Comic posts.

## Manga+Press Image Sizes
These are meant to be used with the_post_thumbnail function. The sizes are defined on the Manga+Press Options page, under the Comic Page Options tab.

* **comic-banner** Creates a "banner image" from the uploaded comic image.
* **comic-page** Creates a "Comic Page" image from the uploaded comic. This image size would be used to display your comic.
* **comic-admin-thumb** Creates an 80x60 thumbnail for the Comics page in the WordPress admin. This is a private image size.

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

## Manga+Press Functions
* [`mangapress_comic_insert_navigation()`](mangapress_comic_insert_navigation): Inserts navigation on single comic pages when "Insert Navigation" is enabled

### New Functions in v2.9
* [`mangapress_get_comic_term_ID()`](mangapress_get_comic_term_ID): Retrieve the ID of the term (Series Taxonomy) assigned to the comic post.
* [`mangapress_get_comic_term_title()`](mangapress_get_comic_term_title): Retrieve the title of the term (Series Taxonomy) assigned to the comic post.
* [`mangapress_get_previous_post_in_loop()`](mangapress_get_previous_post_in_loop): Retrieve the previous comic post from the current one in the Loop.
* [`mangapress_get_next_post_in_loop()`](mangapress_get_next_post_in_loop): Retrieve the next comic post from the current one in the loop.
* [`mangapress_month_link()`](mangapress_month_link): Return a month url specific to comic posts
* [`mangapress_day_link()`](mangapress_month_link): Return a day url specific to comic posts


## Manga+Press Custom Hooks and Filters (for developers)
#### Filters
* [`mangapress_option_fields`](mangapress_option_fields): can be used for modifying array of options fields. Must be run on admin_init.
* [`mangapress_option_section`](mangapress_option_section): can be used to change the available sections/tabs on the Manga+Press Options page (not tested).
* [`template_include_single_comic`](template_include_single_comic): Use to add a template to the template-stack for the Single Comic page.
* [`mangapress_comic_navigation_args`](mangapress_comic_navigation_args):
* [`mangapress_comic_navigation_first`](mangapress_comic_navigation_first):
* [`mangapress_comic_navigation_prev`](mangapress_comic_navigation_prev):
* [`mangapress_comic_navigation_next`](mangapress_comic_navigation_next):
* [`mangapress_comic_navigation_last`](mangapress_comic_navigation_last):
* [`mangapress_comic_navigation_items`](mangapress_comic_navigation_items):


### New in v2.9
#### Actions
  * [`mangapress_after_plugin_activation`](mangapress_after_plugin_activation): Allow other plugins to add to Manga+Press' activation sequence.
  * [`latest_comic_start`](latest_comic_start): Runs at the start of the Latest Comic loop.
  * [`latest_comic_end`](latest_comic_end): Runs at the end of the Latest Comic loop.

#### Filters
  * [`mangapress_comic_front_slug`](mangapress_comic_front_slug): Allow plugins to modify the Comic post-type front slug (default: /comic/)
  * [`the_comicarchive_content_error`](the_comicarchive_content_error): Filters the 'No Comics' message on the Comic Archive page.
  * [`the_comicarchive_content`](the_comicarchive_content): Filters the output of the Comic Archive page. Runs only when Manga+Press doesn't find a suitable template in the current theme.
  * [`the_comic_content`](the_comic_content):
  * [`the_latest_comic_content_error`](the_latest_comic_content_error):
  * [`the_latest_comic_content`](the_latest_comic_content):


## Manga+Press Image Sizes
These are meant to be used with the_post_thumbnail function. The sizes are defined on the Manga+Press Options page, under the Comic Page Options tab.

* **comic-banner** Creates a "banner image" from the uploaded comic image.
* **comic-page** Creates a "Comic Page" image from the uploaded comic. This image size would be used to display your comic.
* **comic-admin-thumb** Creates an 80x60 thumbnail for the Comics page in the WordPress admin. This is a private image size.

## Manga+Press Functions
* [`mangapress_comic_insert_navigation()`](mangapress_comic_insert_navigation): Inserts navigation on single comic pages when "Insert Navigation" is enabled

### New Functions in v2.9
* [`mangapress_get_comic_term_ID()`](mangapress_get_comic_term_ID): Retrieve the ID of the term (Series Taxonomy) assigned to the comic post.
* [`mangapress_get_comic_term_title()`](mangapress_get_comic_term_title): Retrieve the title of the term (Series Taxonomy) assigned to the comic post.
* [`mangapress_get_previous_post_in_loop()`](mangapress_get_previous_post_in_loop): Retrieve the previous comic post from the current one in the Loop.
* [`mangapress_get_next_post_in_loop()`](mangapress_get_next_post_in_loop): Retrieve the next comic post from the current one in the loop.
* [`mangapress_get_calendar()`](mangapress_get_calendar): Display a calendar showing available post-days.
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

#### Actions
  * [`mangapress_after_plugin_activation`](mangapress_after_plugin_activation): Allow other plugins to add to Manga+Press' activation sequence.
  * [`latest_comic_start`](latest_comic_start): Runs at the start of the Latest Comic loop.
  * [`latest_comic_end`](latest_comic_end): Runs at the end of the Latest Comic loop.
  * [`mangapress_comic_metabox_top`](mangapress_comic_metabox_top): **v3.0** Used for inserting content in the top portion of the comic meta box.
  * [`mangapress_comic_metabox`](mangapress_comic_metabox): **v3.0** Comic meta box content markup
#### Filters
  * [`mangapress_comic_front_slug`](mangapress_comic_front_slug): Allow plugins to modify the Comic post-type front slug (default: /comic/)
  * [`the_comicarchive_content_error`](the_comicarchive_content_error): Filters the 'No Comics' message on the Comic Archive page.
  * [`the_comicarchive_content`](the_comicarchive_content): Filters the output of the Comic Archive page. Runs only when Manga+Press doesn't find a suitable template in the current theme.
  * [`the_comic_content`](the_comic_content):
  * [`the_latest_comic_content_error`](the_latest_comic_content_error):
  * [`the_latest_comic_content`](the_latest_comic_content):
  * [`mangapress_get_calendar`](mangapress_get_calendar):
  * [`save_post_mangapress_comic`](save_post_mangapress_comic): Runs when a comic post is saved.
  * [`mangapress_set_image_html_custom`](mangapress_set_image_html_custom): **v3.0** Add new markup for setting the comic image in the meta box.
  * [`mangapress_set_image_html`](mangapress_set_image_html): **v3.0** Modify the default markup for the comic meta box
  * [`mangapress_remove_image_html_custom`](mangapress_remove_image_html_custom): **v3.0** Add new "remove image" markup
  * [`mangapress_remove_image_html`](mangapress_remove_image_html): **v3.0** Modify default "remove image" markup
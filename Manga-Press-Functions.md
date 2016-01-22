## Manga+Press Functions
* [`mangapress_get_previous_post_in_loop()`](mangapress_get_previous_post_in_loop): Retrieve the previous comic post from the current one in the Loop.
* [`mangapress_get_next_post_in_loop()`](mangapress_get_next_post_in_loop): Retrieve the next comic post from the current one in the loop.
* [`mangapress_get_calendar()`](mangapress_get_calendar): Display a calendar showing available post-days.
* [`mangapress_month_link()`](mangapress_month_link): Return a month url specific to comic posts
* [`mangapress_day_link()`](mangapress_day_link): Return a day url specific to comic posts


## Manga+Press Custom Hooks and Filters (for developers)
#### Filters
* [`mangapress_bookmark_styles`](mangapress_bookmark_styles): **v3.0** Modify array of styles responsible for styling the bookmark history popup.
* `mangapress_option_fields`: can be used for modifying array of options fields. Must be run on admin_init.
* `mangapress_option_section`: can be used to change the available sections/tabs on the Manga+Press Options page (not tested).
* `template_include_single_comic`: Use to add a template to the template-stack for the Single Comic page.
* `mangapress_comic_navigation_args`: Modify arguments passed to [`mangapress_comic_navigation`](mangapress_comic_navigation)
* `mangapress_comic_navigation_first`: Modify the markup of the "First Comic" navigation item
* `mangapress_comic_navigation_prev`: Modify the markup of the "Previous Comic" navigation item
* `mangapress_comic_navigation_next`: Modify the markup of the "Next Comic" navigation item
* `mangapress_comic_navigation_last`: Modify the markup of the "Last Comic" navigation item
* `mangapress_comic_navigation_items`: Modify the markup of the entire navigation element

#### Actions
  * `mangapress_after_plugin_activation`: Allow other plugins to add to Manga+Press' activation sequence.
  * `latest_comic_start`]: Runs at the start of the Latest Comic loop.
  * `latest_comic_end`]: Runs at the end of the Latest Comic loop.
  * `mangapress_comic_metabox_top`: **v3.0** Used for inserting content in the top portion of the comic meta box.
  * `mangapress_comic_metabox`: **v3.0** Comic meta box content markup

#### Filters
  * `mangapress_comic_front_slug`: Allow plugins to modify the Comic post-type front slug (default: /comic/)
  * `the_comicarchive_content_error`: Filters the 'No Comics' message on the Comic Archive page.
  * `the_comicarchive_content`: Filters the output of the Comic Archive page. Runs only when Manga+Press doesn't find a suitable template in the current theme.
  * `the_latest_comic_content_error`: Filters the error message output on the Latest Comic page
  * `the_latest_comic_content`: Filters the output of the Latest Comic page
  * `mangapress_get_calendar`: Filter the HTML calendar output.
  * `save_post_mangapress_comic`: Runs when a comic post is saved.
  * `mangapress_set_image_html_custom`: **v3.0** Add new markup for setting the comic image in the meta box.
  * `mangapress_set_image_html`: **v3.0** Modify the default markup for the comic meta box
  * `mangapress_remove_image_html_custom`: **v3.0** Add new "remove image" markup
  * `mangapress_remove_image_html`: **v3.0** Modify default "remove image" markup
**Instructions on configuring Manga+Press are intended for working with the provided child-themes for TwentyEleven, -Twelve, -Thirteen, and TwentyFourteen. Other third-party themes may require additional adjustment.**

### How To Configure Manga+Press
Manga+Press can work out of the box using the available child-themes for TwentyEleven through TwentyFourteen if there is no need for a Comic Archive page or a Latest Comic page.

### Setting up Latest Comic and Comic Archive pages
Start by creating two new pages in the WordPress Admin, then navigate to <b>Settings &gt; Manga+Press Options</b>. On the first tab, labeled "Basic Options," select the pages you created in both the Latest Comic- and Comic Archive drop-downs. Manga+Press includes templates for both these pages, which are loaded by default. For further fine-tuning, add a custom template to your theme — ideally by creating child-theme of your selected theme. For more information on creating child-themes, see the WordPress Codex article on [child-themes](http://codex.wordpress.org/Child_Themes).

#### For 2.8.x
2.8 introduced the option to selectively use templates provided by the theme. This is determined by the "Use Theme Template" option directly below each page drop-down. When this option is checked, Manga+Press will ignore its own templates and look for these templates inside the `comics` directory inside your theme.

#### For 2.9.x
Starting with 2.9, the "Use Theme Template" option has been removed. Manga+Press automatically checks the theme for templates. If no templates are found, then Manga+Press defaults to its own templates. As of 2.9-beta.1, the standard WordPress templates are not supported, see [#37](https://github.com/jesgs/mangapress/issues/37).


##### Note:
The "Order By" and "Comic Posts to Display" options are legacy options and no longer used. These options will be removed in the next version of Manga+Press.
**Instructions on configuring Manga+Press are intended for working with the provided child-themes for TwentyEleven, -Twelve, -Thirteen, and TwentyFourteen. Other third-party themes may require additional adjustment.**

## How To Configure Manga+Press
Manga+Press can work out of the box using the available child-themes for TwentyEleven through TwentyFourteen if there is no need for a Comic Archive page or a Latest Comic page.

### Set up Latest Comic and Comic Archive pages
Start by creating two new pages in the WordPress Admin, then navigate to <b>Settings &gt; Manga+Press Options</b>. On the first tab, labeled "Basic Options," select the pages you created in both the Latest Comic- and Comic Archive drop-downs. Manga+Press includes templates for both these pages, which are loaded by default. For further fine-tuning, add a custom template to your theme — ideally by creating child-theme of your selected theme. For more information on creating child-themes, see the WordPress Codex article on [child-themes](http://codex.wordpress.org/Child_Themes).

#### For 2.9.x
Starting with 2.9, the "Use Theme Template" option has been removed. Manga+Press automatically checks the theme for templates. If no templates are found, then Manga+Press defaults to its own templates.

#### For 2.8.x
2.8 introduced the option to selectively use templates provided by the theme. This is determined by the "Use Theme Template" option directly below each page drop-down. When this option is checked, Manga+Press will ignore its own templates and look for these templates inside the `comics` directory inside your theme.

##### Note:
The "Order By" and "Comic Posts to Display" options are legacy options and no longer used. These options have been removed in Manga+Press v2.9.0.

### Configure Category Grouping
On the "Basic" options tab of the Manga+Press Settings page, the first two options are "Group Comics" and "Use Parent Category." These two options control how navigation between comics is handled. By default, comics navigate between each other regardless of their assigned category.

#### Group Comics
When "Group Comics" is enabled, then comics are grouped according to their mutually assigned categories. For example, if Comic A and Comic B are a part of **Series #1**, but Comic C and -D are a part of **Series #2**, then navigation will exist between Comic A and -B, and Comic C and D — but not between Comics A, B, C, and D.

#### Use Parent Category
This option only works when the "Group Comics" option is selected. It works similar to "Group Comics" but the comics are grouped according to their top-most parent category. In this example, Comics A, B, C, and D are assigned to **Issue #2.1**, which has a parent called **Series #2**, while the next group: Comics E, F, G, and I are assigned to **Issue #3.1**, which has a parent called **Series #3**. Navigation will exist between the comics assigned to **Series #2**, and to the comics assigned to **Series #3** but navigation will not exist between Comic D (Series #2) and Comic E (Series #3).

#### 
### Custom Comic Page image sizes
**coming soon**

### Navigation
#### For 3.0.x
Starting with 3.0, the "Insert Navigation" option has been removed. The content templates that come with Manga+Press already contain the navigation. These template will work with most themes, which removes the need for having an "Insert Navigation" option.

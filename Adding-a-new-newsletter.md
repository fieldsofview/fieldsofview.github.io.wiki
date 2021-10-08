Newsletters are generated on MailChimp. Each newsletter is created with in mail chimp and shared. The template can be exported from mail chimp into a simple html file. This html file is used to add a newsletter entry to the main site.

1. Rename newsletter html file into the respective date.

`mv file.html Newsletter_<month>_<year>.html`

Note that the <month> is full spelling with fist letter capitalised. For example, _October_.

2. Move the file to the appropriate year's folder under the newsletter folder.

`mv Newsletter_<month>_<year>.html fieldsofview.github.io/newsletters/<year>`

3. Edit the `newsletter.html` to add the extra entry. Note that in case there is no entry for a new year, add the same in by copy-pasting it from below. Please note this is YAML and its case-sensitive and indentation-sensitive.

The following illustrates a simple example.

`
 - 
    nl2021:
    -
      categories: 2021
      description: /newsletters/2021/Newsletter_June_2021
      ide: june21
      title: June 2021
    -
      categories: 2021
      description: /newsletters/2021/Newsletter_April_2021
      ide: apr21
      title: April 2021
`

* __categories__ indicates the year.
* __description__ indicates the path to the html file. Note the filename.
* __ide__ indicates the month for classification.
* __title__ name for display.


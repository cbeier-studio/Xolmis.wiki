# Search data

The search field appears in the right-top corner of the window when a tab with data if active. Click the search field or type `Ctrl + F` to set the focus.

Just type the value that you want to search in the field. You get the search results as you type, and it supports partial values.

![search field](https://github.com/cbeier-studio/Xolmis/assets/109050697/6185f585-b015-4573-927f-de3db3050f1f)

## Search the exact value

To search the exact value, start typing `=` (equal) and the value you are looking for. _E.g._: `=abc`

## Search value starting with

The search finds partial values by default, no matter it is in the start, middle or end of the result value. 

To search only values starting with the typed part, start typing `:` (colon) and the part you are looking for. _E.g._: `:abc`

## Multiple words search

If the text you are searching have more than one word, you can use the partial search for each word separating them with spaces. It helps to find composite names. _E.g._: searching for `pip` will return all the `Pipile` species and other taxa, while searching for `pip jac` will return only `Pipile jacutinga`.

## Syllabic search

If you remember only some parts of a word or do not remember how some syllables are spelled, you could search for two or more parts of the same word using the connector `+` (plus). _E.g._: searching for `abro+pus` will return all `Abroscopus` taxa.

# Filtering data

Search and filter values can be used simultaneously.

## Quick filters

The quick filters are accessible at the right toolbar, clicking on the funnel button, it opens a panel with contextual filtering options.

### Boolean filters

![Boolean filter](https://github.com/cbeier-studio/Xolmis/assets/109050697/6ee88861-dd92-4300-8d5d-c3f8077c5a42)

The boolean filters present three options:
* `All`: it is the same as disabling the filter.
* `Yes`: filter for records where the field value is `True`.
* `No`: filter for records where the field value is `False`.

### Tree filters

![Date filters](https://github.com/cbeier-studio/Xolmis/assets/109050697/956bf0aa-15e0-4516-bc10-3c96304600fa)

The values to filter are presented in a hierarchical tree with checkboxes for each value. Check one or multiple values to filter.

### List filters

![List filter](https://github.com/cbeier-studio/Xolmis/assets/109050697/3bf4bbcf-7fbf-442e-ab8f-9d73e5b7cd90)

The filter is presented as a combobox and you can select only one value at a time.

### Lookup filters

![Lookup filter](https://github.com/cbeier-studio/Xolmis/assets/109050697/46adefbf-d628-4648-be29-0a64f1a3a64e)

An edit with a button is presented. Start typing in the edit or click the button to open the find dialog. Find and select the value you want to search. You can select one value at a time.



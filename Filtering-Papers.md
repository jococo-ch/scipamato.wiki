# Filtering Pages

The menu entry `Papers` provides you a complete list of the papers maintained within SiPaMaTo. There are simple filters you can use to narrow down the selection of papers.

[[pics/paper_list_page.png|alt=paper list page]]


## Filtering records

You can filter the records by entering a search string into any one or more of the filter fields. Press Enter to start querying the filtered data.

The text you enter into the filter fields can appear anywhere in the fields that are searched.

If you enter search strings into more than one filter field, a paper has to match all filter criteria to be part of the resulting list (`AND` search).

The strings entered into the filter fields All filters are case insensitive.

### Number Search

The field searchd is the following:

 * Number (No.)

[[pics/paper_list_filter_number.png|alt=Field searched with number search]]

Note: You can only enter a single number, no wildcards, no ranges etc.

### Method Search

The fields searched are the following:

 * Methods
 * Study Design
 * Outcome
 * Pollutant
 * Exposure Assessment
 * Statistical Method
 * Confounders

[[pics/paper_list_filter_method.png|alt=Fields searched with method search]]

### Authors Search

The fields searched are the following:

 * Authors
 * First Author

[[pics/paper_list_filter_authors.png|alt=Fileds search with authors search]]

### Publication Year

There are two filter fields:

* Pub. Year (from)
  Limit the list of papers to those issued in the specified year or later.
* Pub. Year (until)
  Limit the list of papers to those issued in the specified year or before

If you enter a value in both fields, your limiting the list of papers to those issued in or between the two specified years.

### All other fields

Any search term entered into the `Search all other fields` filter field will be applied to all other fields, i.e.

* DOI
* Location
* Title
* Goals
* Population
* Place/Country (study name)
* Participants
* Study Duration
* Results
* Exposure (Range)
* Effect Estimate/Results
* Measured Outcome
* Comment
* Internal
* Original Abstract

Note: ID and PMID is currently not searched from this page.


## Sorting the results

Note that the sort indicator is in the *right* of the column title. This can be a little confusing if the column is very wide.

[[pics/sort_indicator.png|alt=The sort indicator in the result list]]

The third sort indicator in the screen shot above belongs to *Year* while the sort indicator for Title is on the very far right.

## Navigation between the papers in the result set

If your search results in multiple results, you can navigate between the different papers in the result list from the paper edit page directly. Assume your search has the following result set:

[[pics/navigation_01_list.png|alt=The result list with 28 items]]

Enter paper with id 37 (author Kubesch) by clicking the title.

[[pics/navigation_02_enter.png|alt=Paper 37]]

If you click on the button `previous`, SiPaMaTo will leave the current paper and navigate back to the previous item in the result list: author Strak with Id 38.

[[pics/navigation_03_previous.png|alt=Previous paper with id 38]]

If you reach the first item, the `previous` button will be rendered disabled. As is the `next` button if you forward to the last item in the result list.

**Note:** Currently there is a known issue with saving and also navigating between the result items: SiPaMaTo looses track of on which field the focus was previous to saving or navigating to other papers. It will always be the first tab which is shown after the save or navigation step.
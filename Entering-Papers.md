# Entering a New Paper

## Overview

1. Select menu `Paper`
1. Click the button `New Paper`. The Paper Entry Page opens.
 [[pics/entering_papers_01_new.png|alt=Initiating a new Paper]]
1. Enter at least all required fields.

The paper is saved and updated automatically. Optionally you can click the button `Save` to save your changes.

You can tell if the paper has been saved by looking at the fields `ID`, `Created`, `Last modified`. If they have values, the paper has been saved at least once.

* A paper that has not yet been saved:

 [[pics/entering_papers_02a_unsaved.png|Unsaved paper]]

* Apaper that has been saved:

 [[pics/entering_papers_02b_saved.png|Saved paper]]


## Required Fields

The following fields are required - you cannot save the paper before having added some valid value to all of them:

* Authors
* First Author
* Title
* Location
* Publication Year
* Goals

## Validated Fields

Next to the required fields, there are some additional validations, that try to guarantee meeting some minimum requirements about valid papers. The following fields are validated:

### Authors

The authors field matches the authors from PubMed.

* A single Author consists of the name plus the initials, separated by a space.
* Multiple authors are separated by commas.
* The last author must be followed by a period (`.`).

[[pics/entering_papers_03a_authors.png|Example for the Authors field]]


### Publication Year

The publication year must be in the range of [1500, 2100].


### Digital Object Identifier (DOI)

Validation of DOI can become very complex. SiPaMaTo applies a reasonably balanced regex pattern that should match the use cases. See:

https://www.crossref.org/blog/dois-and-matching-regular-expressions/

* The DOI must start with `10.`
* It continues with 4 to 9 digits
* It further continues with at least one character out of `-._;()/:`, capital letters or digits

[[pics/entering_papers_03a_authors.png|Example for the Authors field]]

We'll have to extend it if we run into problems with it.

For further reference about DOI, see https://www.doi.org/


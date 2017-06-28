# Entering a New Paper

## Overview

1. Select menu `Paper`
1. Click the button `New Paper`.
 [[pics/entering_papers_01_new.png|alt=Initiating a new Paper]]
1. The entry page opens. Initially, SciPaMaTo will provide special values indicating 'not available' in all required fields, i.e. for all fields that are guarded by the database to not have missing values.
 [[pics/entering_papers_01a_na.png|alt=N.a. values in new papers]]

The paper in this state is not saved yet, but it's saveable, as all required fields have _some_ value. You could either click the button `Save` to actually save the paper or modify any field. The paper will be saved immediatly.

You can tell if the paper has been saved by looking at the fields `ID`, `Created`, `Last modified`. If they have values, the paper has been saved at least once.

* A paper that has not yet been saved:

 [[pics/entering_papers_02a_unsaved.png|Unsaved paper]]

* Apaper that has been saved:

 [[pics/entering_papers_02b_saved.png|Saved paper]]


## Required Fields

The following fields are required - you cannot save the paper before they have some valid value to all of them:

* Number (No.)
* Authors
* First Author (is usually filled in automatically, but can be overridden)
* Title
* Location (Place published)
* Publication Year (Pub. Year)
* Goals

SciPaMaTo assigns a free Number to the `number` field automatically. Feel free to change the value, but it must not be used on another paper, otherwise you'll get an error message.

In new papers SciPaMaTo fills the remaining required fields with dummy 'n.a.' values matching the field format specification, i.e.

* 'N A.' for the author field
* 'n.a.' for Location, Title and Goals
* '1500' for the publication year.

Make sure you replace those dummy values with the real data.

## Entering the paper

The easiest way to start entering the real values is by importing from PubMed. All you need to do is supplying the `PMID` and hitting the button `PubMed`.

[[pics/entering_paper_pmid_pubmed_sync_01.png|Supply PMID]]

SciPaMaTo will access PubMed through it's API (Application Programming Interface, see [PubMed](https://www.ncbi.nlm.nih.gov/home/develop/api/)), access the article with the specified PMID and walk through all fields. If the field in SciPaMaTo is empty or contains the respective 'n.a.' value, SciPaMaTo fills the Pubmed value into the respective SciPaMaTo field.

[[pics/entering_paper_pmid_pubmed_sync_02.png|Synchronized from PubMed]]

The fields that can be extracted from PubMed are:

* authors
* first author
* title
* location
* DOI
* publication year
* original abstract

Please note the following:

* You still need to click the button `save` to actually save the imported values from PubMed
* The field `Goals` remains the only required field with the 'n.a.' dummy value. Please make sure to enter the relevant content manually.

If one of the fields synchronized from PubMed already contains a value which is different from it's 'n.a.' value, SciPaMaTo will not modify the value. It will only compare it against the respective PubMed value and report any differences (except for the field `original abstract`, which may have subtle differences that are difficult to control).

Then continue to enter fields relevant to that paper. SciPaMaTo will save the paper after each change.

Let's illustrate the comparison of already entered papers with the current PubMed:

SciPaMaTo will provide feedback after having processed the PubMed data. If
* all fields were already supplied and match the fields from PubMed, SciPaMaTo simply confirms that all fields match.
 [[pics/entering_papers_pubmed_synch_allequal.png|All compared fields match]]
* one or some fields are populated but differ from the content coming from PubMed, SciPaMaTo let's you know the PubMed content:
 [[pics/entering_papers_pubmed_synch_issues.png|Two compared fields differ]]

## Validated Fields

Next to the required fields, there are some additional validations, that try to guarantee meeting some minimum requirements about valid papers. The following fields are validated:

### Number

The number must be a postive number which has not yet been assigned to another paper. SciPaMaTo will supply a free number, but you're free to change it - as long as it meets the validation criteria.

### Authors

The authors field matches the authors from PubMed.

* A single Author consists of the name plus the initials, separated by a space.
* Multiple authors are separated by commas.
* The last author must be followed by a period (`.`).

[[pics/entering_papers_03a_authors.png|Example for the Authors field]]


### Publication Year

The publication year must be in the range of [1500, 2100].


### Digital Object Identifier (DOI)

Validation of DOI can become very complex. SciPaMaTo applies a reasonably balanced regex pattern that should match the use cases. See:

https://www.crossref.org/blog/dois-and-matching-regular-expressions/

* The DOI must start with `10.`
* It continues with 4 to 9 digits
* It further continues with at least one character out of `-._;()/:`, capital letters or digits

[[pics/entering_papers_03b_doi1.png|Example for the DOI field]]

We'll have to extend it if we run into problems with it.

For further reference about DOI, see https://www.doi.org/


## Deriving the First Author from Authors

SciPaMaTo tries to pick the first author from the authors field dynamically and place it into the First Author field (only the name, ignoring the initial).

If you choose to override this behavior manually, you can check the `Override` checkbox. It let's you manually enter any text into the First Author field.

This can be useful if the parsing logic built into SciPaMaTo to extract the first author is not suitable.

[[pics/entering_papers_04_first_author.png|Manually overriding the first author]]


## Codes

On the third tab of the paper entry page, there are eight code categories providing different classes of codes. You can select one or more code within each code class.

You can either use the mouse to select/unselect options (simply click to select, click again to unselect) or use your keyboard. The most important keys:

* `Tab`/`Shift+Tab` to move from one field to the next
* `Enter` to open the select box
* `Cursor up/down` to move between the options within the list
* `Enter` to select an option or unselect it

The select boxes have an auto-complete functionality: Once a select box has the focus, you can simply start typing to reduce the options that are shown. You can type part of the name of an option, including the code itself.

## Main Exposure Agent

SciPaMaTo automatically populates the code of the first chosen option of CodeClass 1 into the field Main Exposure Agent. If you want to change the latter, you have to clear the codes from code class 1 and restart again until the Main Exposure Agent matches your intent.

[[pics/entering_papers_05_main_code_cc1.png|Main Code of CodeClass 1]]

## Attached Documents

You can attach documents to a paper by uploading it in the `Attachments` tab. It is recommended to upload PDF documents, but you can upload any type of document (Word, Excel etc.). Once the files are uploaded, you can open them by clicking the file name. Click the trash icon to delete an attachment.

[[pics/attachments.png|Attachment tab]]

There are two ways how to upload documents:

* Click the `Add files...` button and select one or more files from your file system.
* Drag and drop: Open the folder containing the document(s) (e.g. using Explorer), then drag the document(s) and drop them on the Upload buttons.

In either case, the upload will start automatically. You will see the uploaded files in the file list after the download completes. Please note that the progress bars continue to spin after the upload is finished. Just click on Cancel to remove them if they disturb you.



# Importing Papers from PubMed

## Introduction

Next to the possiblity to import or compare a papers field with PubMed from within the paper using `PMID`, there's another way of importing one or more papers via the PubMed web interface. You can export PubMed content as XML file. SciPaMaTo is able to process the XML and create SciPaMaTo paper entries from the exported content.

The SciPaMaTo paper fields that can be populated from the PubMed XML are:

* PM ID
* authors
* first author
* publication year
* location
* title
* doi
* original abstract

**Note:** The imported paper is not yet consistent. There are some fields that should be present which cannot be populated from the PubMed export (`Goals`). The next time you open the paper, you should explicitly save the paper to have SciPaMaTo validate your paper and highlight mandatory fields that have not yet been provided.

## The Procedure

In order to import one or more articles into SciPaMaTo, you need to perform the following steps:

* Export from PubMed
  * Use your browser to access [PubMed](https://www.ncbi.nlm.nih.gov/pubmed)
  * Use the PubMed search capabilities to find the list of articles (or the article) you want to export
  * Export the article(s) to file using file format `XML`. Depending on the browser you're using and your configuration, it will save the downloaded file e.g. into the `Download` directory on your computer.
    [[pics/pubmed_export.png|Exporting paper(s) as XML from PubMed]]
  * Open the exported file and copy the entire XML content into your clipboard (see note on the bottom of the page if you get errors).
    [[pics/pubmed_export_xml.png|Extract from exported XML file]]
* Import the articles into SciPaMaTo
  * Access the PaperList page
  * Click the button`PubMed XML`
    [[pics/pubmed_import_trigger.png|Request XML import]]
  * Paste the copied content of the XML file from your clipboard into the popup.
    [[pics/pubmed_import_paste.png|Paste XML content into popup]]
  * Click the button `Process`

SciPaMaTo now tries to parse the XML and extract the articles contained within. For each article, SciPaMaTo checks if there is already an article with the given PMID.

* If the article exists within SciPaMaTo, it does not import the PubMedArticle and informs you about it.
 [[pics/pubmed_import_exists.png|Import unsuccessful due to paper already existing]]

* If the article is new, SciPaMaTo saves the article with the information extracted from the XML and also lets you know about it.
 [[pics/pubmed_import_imported.png|Successful import into SciPaMaTo]]

If your XML contains more than one PubMed article, SciPaMaTo informs you about the import status of every single article.

[[pics/pubmed_import_multiple.png|Importing multiple papers via XML import from PubMed]]

**One note about copying the XML file from PubMed:** If your browser opens the XML file within a browser window, it might state a message on top about missing style information. This message is not part of the XML document itself and must not be copied and later pasted into the SciPaMaTo popup, as the additional text results in an invalid XML and therefore an import error. Only copy from 

```
<?xml version="1.0"?>
```
all the way down to 

```
</PubmedArticleSet>
```

The recommended way to open the XML file is in a decent editor (e.g. NotePad++ on Windows).

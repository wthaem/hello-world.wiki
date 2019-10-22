Prev () | [Home](Home) | [Manual](DocMain) | [Index](AxAdvIndex) | () Next
- - -
 
***Table of contents***

* [Manage table of content on Wiki page](#manage-table-of-content-on-wiki-page)
    * [The `AddToc.py` script](#the-addtocpy-script)
        * [Purpose of the script](#purpose-of-the-script)
        * [Running the script](#running-the-script)
        * [Using the script in a client-side hook](#using-the-script-in-a-client-side-hook)
        * [Limitations of the script](#limitations-of-the-script)
            * [C1.) Compile the GDAL library, http://www.gdal.org/](#c1-compile-the-gdal-library-httpwwwgdalorg)
            * [The _Markdown_ Language](#the-markdown-language)
            * [The `markdown` language in action](#the-markdown-language-in-action)
            * [View / Edit Details](#-view--edit-details)
            * [Only lowercase German non-ASCII: Lüdenscheid](#only-lowercase-german-non-ascii-lüdenscheid)
            * [Spanish and German characters: Äáäéíñóöúü should work in GH, not with Chrome](#user-content-spanish-and-german-characters-Äáäéíñóöúü-should-work-in-gh-not-with-chrome)
            * [Загрузка файлов из Интернета - doesn't work with Chrome](#user-content-Загрузка-файлов-из-Интернета---doesnt-work-with-chrome)
            * [Cyrillic text Mixed with Other text: Загрузка файлов из Интернета - doesn't work with Chrome](#user-content-cyrillic-text-mixed-with-other-text-Загрузка-файлов-из-Интернета---doesnt-work-with-chrome)
        * [Used anchor building (slugify) method](#used-anchor-building-slugify-method)
    * [Differences in rendering TOC's ](#differences-in-rendering-tocs)

* * * * * * * * * *
 

# Manage table of content on Wiki page

The Markdown language for Bitbucket supported a `[TOC]` macro which created and updated automatically a table of content (**TOC**) on each Wiki page.

There is no known way to create and update a TOC in a similar way in GitHub.

For obvious reasons, GitHub doesn't allow to execute arbitrary code on their servers as part of server-side Git hooks. 

Thus, the easiest way to create and update TOC's on Wiki pages is to use a client-side script on a local copy of the remote Wiki. This approach is similar to the handling of navigation bars for Wiki pages and it has the same disadvantages:

* If a Wiki page is edited on the server, then the TOC may get out of sync.
* If a Wiki page is edited locally, then the user should run a script to handle necessary updates of the TOC. This can be automated with a client-side hook, but this hook needs special manual installation of the hook by each local user.

## The `AddToc.py` script

### Purpose of the script

This script finds all pages/files in the Wiki and adds or updates the table of contents to those files which have a navigation bar. There is a list of MD files (exception list) that don't get a TOC.

### Running the script

* Run first `git pull` before locally editing Wiki pages or running the script
* After finishing with edit open a command window, change to the `Tools` subdirectory of the Wiki and run the script `AddTOC.py` located in this subdirectroy.
* `stdout` informs about actions carried out on the Wiki pages. There are 3 types of output messages:
    * `Page left without TOC:  ..\file.md`   - no TOC added to this file, file is on exclusion list
    * `TOC on page ok.         ..\file.md`   - file has valid TOC, no change to the file
    * `TOC updated:            ..\file.md`   - file has been changed and has got updated (or new) TOC


### Using the script in a client-side hook

The script can be started automatically during a commit when defining a client side hook. To confiure the hook put a file with the name `pre-commit` into the `hook` subdirectory of the local Wiki copy with the following content:

~~~
python ./Tools/AddToc.py
git add -u 
exit 0
~~~

**Prerequisite:** Python must be installed.

### Limitations of the script

The following limitations hold true for the script and the handled MD files:

* Supported languages are English, German, Spanish, and Russian. If other languages than the mentioned ones are included in the Wiki, then the list of respective
  non-ASCII characters has to be updated in the script.
* Filenames in the complete Wiki including QMapTool should be unique
* Restrictions for header lines:
    * a header line should have its "#" prefixes starting in column 1
    * header lines should be unique within a Wiki page
    * header lines should be on 1 line
* Supported header line formats:

#### C1.) Compile the GDAL library, http://www.gdal.org/

#### The _Markdown_ Language

#### The `markdown` language in action

#### ![EditDetails](images/DocGisItemsWpt/EditDetails.png) View / Edit Details

*Remark:* If `EditDetails` appears in front of `View / Edit Details`, then referenced image file is not found and instead of the image there appears the supplied image title.

#### Only lowercase German non-ASCII: Lüdenscheid

#### Spanish and German characters: Äáäéíñóöúü should work in GH, not with Chrome

#### Загрузка файлов из Интернета - doesn't work with Chrome

#### Cyrillic text Mixed with Other text: Загрузка файлов из Интернета - doesn't work with Chrome



* The TOC starts with the special line "***Table of contents***"
* The TOC ends with the special line "* * * * * * * * * *"
* The TOC should be located immediately after the navbar
* The TOC shouldn't changed manually


### Used anchor building (slugify) method

## Differences in rendering TOC's 

Markdown files (Wiki pages) can be rendered using various rendering engines: GitHub, BitBucket, Google Chrome with markdown extension, ...

These rendering engines are using different rules for link/anchor building in the case of non-ASCII header lines. The given script creates TOC's for rendering in GitHub. TOC links for header lines with non-ASCII characters might be broken when using different rendering engine. 

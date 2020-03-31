[Prev](DeveloperTranslate) (Add translations) | [Home](Home) | [Manual](DocMain) | [Index](AxAdvIndex) | (Recommendations for editing QMS Wiki pages) [Next](AxMaintainAutoPages)
- - -

***Table of contents***

* [Developing Documentation](#developing-documentation)
    * [Prerequisites](#prerequisites)
    * [The Markdown language](#the-markdown-language)
    * [General recommendations for editing Wiki pages](#general-recommendations-for-editing-wiki-pages)
    * [QMapShack-specific rules for Markdown use](#qmapshack-specific-rules-for-markdown-use)
    
    * [Offline Editing](#offline-editing)

* * * * * * * * * *


_(Valid as of QMapShack version 1.14.1)_

 
# Developing Documentation

## Prerequisites

If you want to contribute to the _QMapShack_ (QMS) documentation Wiki at
GitHub, the following conditions must be met:

*   **Most important:** You should have sufficient knowledge of the
    _Markdown_ language!
*   You have registered at
    [GitHub](https://GitHub.com/ "GitHub registration") and know your
    password.
*   If you want to do more than just correcting a typo (which can also be
    done directly on the
    [GitHub server](https://GitHub.com/Maproom/qmapshack/Wiki "GitHub server")), you should be working on a
    local clone of the QMapShack Wiki repository at GitHub.

    If you have [git (tool for access to GitHub revision control system)][GitInstall] installed,
    you can clone the _QMapShack_ Wiki by issuing the command

           git clone https://GitHub.com/Maproom/qmapshack.Wiki.git QMapShack-doc
          
    Files are copied to the `QMapShack-doc` directory.

    When working with a local Wiki copy it is essentail to have a good knowledge of the `git` tool for keeping the local copy and the repository on the server consistent.
*   Use an editor that supports UTF-8 encoded files. Any editing must be done with this encoding. Never use Latin-1 or other encodings!

    This is required because the _Markdown_ language implemented on the GitHub server does not pass any HTML entities like for instance `&amp;`, `&ecirc;`, or the equivalent forms for the latter, `&#234;` and `&#x000EA;`, on to the HTML code. Rather it renders `&amp;` into `&amp;amp;` which will then again be displayed literally as `&amp;` by your browser.  This is not a problem as long as you are only typing English text using 7-bit ASCII characters, even using any of the characters `&<>[]{}`.  But as soon as you are using German umlauts, French accented characters, or even more exotic glyphs, you cannot just use their standard HTML entities but rather **you have to make sure your editor correctly encodes these characters as UTF-8** or they will not be displayed properly.  And of course you'll have to know how to tell your editor to insert an UTF-8 character, say `Ê`  directly into your file.
*   When creating new pages for the Wiki you must have access to the Unix tools  `awk/gawk, make` and  `bash`. Windows users may install for this purpose the [MSYS][MSYS] package.

## The Markdown language

*   **Documentation** regarding the _Markdown_ language can be found at
    various places:

    *   John Gruber's original
        [_Markdown_ syntax definition](https://daringfireball.net/projects/markdown/syntax "Markdown syntax")
        dating back to 2004.

    *   [GitHub Flavored Markdown Specification][GFM]

    *   Finally, you can look into any of the `*.md` files in this
        repository and at the same time point your browser to the
        corresponding web page at the
        [GitHub server](https://GitHub.com/Maproom/qmapshack/Wiki)
        to see the effect of a particular _Markdown_ clause.  And if you
        want to see the HTML source of the current page in your browser,
        and your browser happens to be _Firefox_, just type `Ctrl-u`
        (other browsers may or may not need different handling, but most
        decent browsers will be able to display the HTML source of the
        current page one way or the other).

*   **Important note:** Mind that a _Markdown_ file isn't just a text
    file you're looking at using a browser.  For instance, a _Markdown_
    file containing the line

            For more information see here: http://x.y.z.com

    will result in an HTML file where you cannot even click the URL in
    your browser!  Instead, this line should be written as

            For more information see [here](http://x.y.z.com).

    in _Markdown_.  In this case the word "`here`" will be clickable in
    your browser, taking you to "`http://x.y.z.com`".

*   **Fragment identifiers:** This term refers to the optional last part
    of a URL which is separated from the rest using a _hash sign_ ("`#`"),
    as in "`http://x.y.z.com#chapter_1`".  When you click such a URL, the
    part to the left of the hash sign ("`http://x.y.z.com`") specifies the
    HTML file to be opened, while the fragment identifier to the right
    of the hash sign ("`chapter_1`") specifies a label defined somewhere
    in the HTML code itself to which your browser then is pointed.

    Using _Markdown_ you cannot directly define your own fragment
    identifiers but _Markdown_ implicitly defines several fragment
    identifiers which you can then use in URLs, provided you know them.
    To refer to a fragment identifier defined in the current
    file use something like

        [Text](#identifier)

    and to refer to a fragment identifier in another file in the same
    directory use

        [Text](File#identifier)

    _Markdown_ implicitly defines the fragment identifiers for headers using the following rules:

    * Convert letters to lowercase letters
    * Remove anything that is not a letter, number, space, underscore or space 
    * Replace each space with `-`
       
    Thus the header line

        ## Example Header

    will be labeled 
    
        example-header

    * __Important remarks:__ 
        * The above mentioned rules hold true only for the case that the text in the header line consists only of ASCII characters.
          For text with non-ASCII characters the construction rules for fragment identifier are more complicated.
        * Valid fragment identifiers working in the GitHub Wiki may not work when using them in other browsers.
        * A reliable way to find a fragment identifier for a header is as follows:       
            * Upload the page to the GitHub Wiki and open it there.
            * Goto the source text of the Wiki page (use context menu!).
            * Find the header text in the source text.
            * Take the value of the HTML `id` attribute as fragment identifier.
            * _Example of source code and fragment identifier for header with non-ASCII characters:_
            
               Header line with cyrillic (i.e. non-ASCII characters):
               
                   ## Cyrillic_text: Загрузка файлов из Интернета
                   
               HTML source code in GitHub:
               
                   <h2>
                   <a id="user-content-cyrillic_text-Загрузка-файлов-из-Интернета" class="anchor" 
                      href="#cyrillic_text-..."   (...: url-encoded cyrillic text)
                      aria-hidden="true">
                      ...
                   </a>
                   Cyrillic_text: Загрузка файлов из Интернета
                   </h2>

               GitHub-specific fragment identifier for given header:  

                   user-content-cyrillic_text-Загрузка-файлов-из-Интернета         

               _Remark:_ the identifier shown is different to the one used e.g. in Google chrome for the same header.                    
          
## General recommendations for editing Wiki pages

*   If the file you want to edit does **not yet exist**, select a
    **blank-free** name for it which **only** consists of **plain upper-
    and lowercase non-ASCII characters** (no accented characters, no umlauts, no non-ASCII characters!),
    **digits**, and **underscores** (`_`). Do your best to mimic the naming scheme used by aleady existing files.

*   If the file you want to edit does **not yet exist**, create it in
    sub-directory `playground`.  This way your new file does
    neither disturb others 
    while you are developing the contents of your file nor do other
    people's operations add currently unwanted changes to
    your file which is still in the making.  And you can develop your
    file at your own pace over a longer period of time or also ask
    others to have a look at it before it is _really_ added to the Wiki.
    
    Mind that links in your new file which point to other Wiki
    files now have to be temporarily prefixed with `../` as in

        [Text](../File)

    or they will not be resolvable while you inspect your work online on
    the GitHub server or offline by manually converting it to HTML.
    
    Having finished editing move your file to its final location and don't forget to commit and push your changes to the server repository using the ` git` tool.

*   If the file you want to edit does **not yet exist**, do not try to
    manually add to it the navigation bars you see in all the other Wiki
    files because this could cause confusion later.  Just start your file with its first header line.
    

*   If you are editing an **already existing** `*.md` file, leave the
    navigation bars at the top and bottom of it alone.  The top 
    navigation bar looks like

            [Prev](... | [Home](... | [Manual](... | ...
            - - -

    while the bottom navigation bar looks like

            - - -
            [Prev](... | [Home](... | [Manual](... | ...

*   Do not use the _Markdown_ directive "`- - -`" to insert a horizontal
    rule, that is, a horizontal line running from the left edge of the
    browser window to the right edge.  This special way of coding a
    horizontal rule is regarded as part of the navigation bars and will be
    removed anywhere else in the file when the navigation bars are
    automatically inserted or updated.  Rather use the _Markdown_
    variants "`---`" or "`***`", if you need a horizontal rule somewhere
    in your _Markdown_ file.

*   Be conservative: try to maintain the general look of the original
    file.

*   You can edit an existing or create a new `*.md` file either
    [online](#online-editing) or
    [offline](#offline-editing), the latter being the
    preferred method.  **Online editing is discouraged and should only
    be used for minor changes like correcting a typo!**

    One reason for discouraging online editing is that it causes the
    GitHub server to use a stereotype "`Edited online`" commit
    message which doesn't convey any real information as to **why** a
    particular change was made to the Wiki repository.  But keeping
    track of why a change was introduced is one of the benefits of
    maintaining the Wiki as a _GitHub_ repository.  Another
    reason for discouraging online editing is that the GitHub server
    does neither check the contents of your file nor update its
    navigation bars.  So either don't use online editing at all or only
    use it for really trivial changes.

    And finally, being able to use your favorite editor at home will
    presumably make life more easy for you, should the editing involve
    major searching, mass changes, or cut and paste operations.

*   Thoroughly check your edits, in particular make sure **you don't
    introduce unresolvable links**.  This checking can of course be done
    more easily and more thoroughly offline and thus this is just
    another reason for discouraging online editing.

## QMapShack-specific rules for Markdown use

* Use GFM-compatible Markdown.
* New pages must have ASCII-only filenames.
* All extensions for filenames (`.md` and some others used in the Wiki) must be lowercase.
* The coding of Wiki pages must be UTF-8. Don't use other codings like Latin-1! Don't use editors not suporting UTF-8!
* Use only `ATX`-type section headers, i.e. those initialised by one or more hashes `#`. Don't use setext-type section headers (those with underlining in next line).
* Each page must have exactly one top-level header.
* Use a header only once on a page (i.e. headers on a page must be unique).
* Don't use extra formatting in headers (images, emphasis, links).
* Don't use footnotes (not supported in GitHub Wiki).
* Add a title to each link, i.e. in a link of the form (backslashes are added to avoid interpretation as link!)

         !\[text\]\(url "text2")

    `text1` and `text2` must be meaningful strings.
* Edit the table of contents of the page properly.
* Save snapshots for Wiki pages in the Wiki itself and not in the cloud or somewhere else in the Internet.
* Limit the size (especially the width) of images. Large images in MD/HTML files are automatically scaled by some browsers (so-called "responsive images"). 
  This doesn't hold true for some versions of the Qt help browser used to display offline QMS help. 
 
## Further recommendations for editing Wiki pages

* Be aware that the formatting of a Wiki page as seen on the GitHub server and the one seen in some local Markdown browser may be different. Thus, always check formatting on the server as last editing step.
* Spell-check the text.
* Test carefully, if formatting is correct. Pay special attention to
    * correct indentation (lists, images, code, ...)
    * correct use of empty lines
* Test if links work correctly. Repeat the test after uploading the page to the repository on the server. When using non-ASCII characters in a header then check carefully, if links to this header work correctly.
* Images for the QMS part are located in child folders of the `images` folder. Those for QMT are located in the `QMapTool\images` folder (without further subfolders).
* The QMapTool (QMT) Wiki part is located in the `QMapTool` subfolder of the QMS local Wiki folder. 
* Links to images in MD pages of the QMT Wiki have the form required by GitHub (the relative path to the image should be `QMapTool/images/`).

    _Example (backslashes are added to avoid interpretation as link!):_
  
        !\[Input of ...\]\(QMapTool/images/RefToolCoord.jpg "Input of ...") 
      
* `QMapTool` is the only subfolder with MD files. All QMS MD files of the Wiki should be 
  located in the root directory of the Wiki.
* The GitHub Wiki merges the QMS and QMT part filenames into one large list of filenames. 
  This implies, that filenames in the complete Wiki (QMS and QMT) must be unique. To achieve this, some 
  filenames start with a `QMT` prefix. 
* Offline help for QMS and QMT is split into 2 separate packages. In links from the QMS part of the Wiki to the QMT part or vice versa the target address must be an external link to the Wiki on the server (i.e. a link to `https://GitHub.com/Maproom/qmapshack/Wiki/...`. Otherwise, the offline link can't handle the link.
* Only files in the root directory and the `QMapTool`, `images`, and `Downloads` are used when preparing QMS and QMT offline help. When using additional subdirectories then the generation of the offline help must be adjusted.

  

## Offline Editing

*   Additional Prerequisites:

    *   You have _GNU_ `gawk` to run `make nav` against the repository.
        The script `NavBar.sh` uses some `gawk` specific features, like
        a function `match()` which takes three arguments, function
        `gensub()`, and perhaps a few others.
* Just open an existing `*.md` file you want to edit or create a new one (**in sub-directory `playground/`, as recommended [above](++++++++++) in your favorite **UTF-8 capable** editor and edit it to your heart's content.

    **Mind that the `.md` extension is mandatory when creating a new  _Markdown_ file offline!**  If you omit the `.md` extension, neither the local scripts nor the GitHub server will recognize your file as a _Markdown_ file.

*   If you finally decide to really include your new file into the Wiki,
    some more steps are necessary:

    *   If your file contains _Markdown_ inline links
        "\[...]\(../_TargetFile_)" to link to other Wiki files, edit it
        one last time and change all strings "]\(../" to just "]\(" or
        else these links will no longer be resolvable from the new file
        location.  Likewise, if your file contains _Markdown_
        reference-style links "\[...]: ...", replace all matches of the
        regular expression "(\\]:[ \t]+)\\.\\./" with just "\1", the
        part matching the parenthesized sub-expression.

    *   Move your file one directory level up by issuing the commands

            cd /YourPathTo/playground	
            mv YourNewFileName.md ..

    *   If your file isn't reachable via some link occurring in one of
        the other `*.md` files, it is dead.  Or at least as good as
        dead.  There is a good chance that nobody ever reads your text.
        So there should always be at least one link to it in the other
        `*.md` files.  There are two categories of files:

        *   **The general case:** your file covers some self-contained
            topic.  Most of the existing `*.md` files belong to that
            category.  In this case it's sufficient to insert the link
            to your new file at a suitable place in file `DocMain.md`.

*   If you are done with editing, `cd` to the top level directory of
    your Wiki repository, if necessary, and issue the command

            make nav

    to ensure all your changed `*.md` files are in a consistent state
    which is usable both, locally and online.  This includes fixing some
    URLs as well as adding or updating both, the top and bottom
    navigation bars and the table of contents of each `*.md` file
    affected.  Then run

            git commit -a
            git push

    The first command will mark any added or removed files accordingly
    for both, _Mercurial_ and the `make check` command, while the latter
    command will report unreferenced or undefined _Markdown_ links,
    unreferenced files, but allso uncommitted changes (which surely are
    there, currently).

    Mind however that the `make check` command does not just check the
    files containing your current changes, but rather checks the whole
    Wiki repository[^4].  That's why we are comparing the current output
    of `make check` in such a way to the output saved in file
    `/tmp/initial-repo-state` that any problem lines introduced by your
    own recent work are marked with a `+` sign in column 1.  For the
    time being leave any problems not introduced by your own recent work
    alone (if you want to resolve them at all, resolve them in a
    separate changeset later).  Correct the problems just introduced by
    you and run `make check` again.  Repeat that process until the only
    problems found by `make check` and introduced by your own recent
    work are in the final section "Uncommitted changes".

*   If you have reached that point, keep your GitHub password ready
    for pushing the repository upstream and run the commands

            git commit
            git push

    Under some circumstances (in particular when running it for the very
    first time) the command `make nav` might process more than just the
    files you changed.  However, it should normally not introduce any
    real changes (not even changes to file modification dates) which
    aren't caused by your own work.



Thus the way `make check` works implies that it can neither find undefined _Markdown_ links in `playground/*.md` files nor correctly check local _Markdown_ links pointing to or into _untracked_ files not (yet) _marked for addition_.

[GitInstall]: https://git-scm.com/book/en/v2/Getting-Started-Installing-Git "Git installation"
[GFM]: https://GitHub.GitHub.com/gfm/ "GitHub Flavored Markdown Specification"
[MSYS]: https://www.msys2.org/ "MSYS installation"

- - -
[Prev](DeveloperTranslate) (Add translations) | [Home](Home) | [Manual](DocMain) | [Index](AxAdvIndex) | [Top](#) | (Recommendations for editing QMS Wiki pages) [Next](AxMaintainAutoPages)

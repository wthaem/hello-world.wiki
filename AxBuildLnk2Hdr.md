



***Table of contents***

* [Building links to Markdown headings](#user-content-building-links-to-markdown-headings)
    * [Purpose](#user-content-purpose)
    * [Recommended restrictions for header lines in QMS Wiki](#user-content-recommended-restrictions-for-header-lines-in-qms-wiki)    
    * [General slugify procedure](#user-content-general-slugify-procedure)
    * [Preprocessing rules](#user-content-preprocessing-rules)
    * [Slugify rules for characters](#user-content-slugify-rules-for-characters)    
    * [Postprocessing rules](#user-content-postprocessing-rules)
    * [Emojis](#user-content-emojis)
    * [Heading examples](#user-content-heading-examples)
    * [Links to heading examples](#user-content-links-to-heading-examples)    
    
* * * * * * * * * *




# Building links to Markdown headings

## Purpose

[Markdown-formatted Github Wiki][gfm] pages consist of sections and subsections. Each section starts with a heading which in the QMS Wiki must be in the [ATX format][atx_format], i.e. start with a sequence of "`#`" markers. 

This page describes a set of rules for building correct Github-compatible links to headings (so-called *slugify rules*) for QMS Wiki pages. Slightly different rule sets may result in correct Github-compatible links, too.

Slugify rules found on the Internet are typically formulated for headings consisting of ASCII characters only (English text). Such rules are not sufficient for handling headings in the QMS Wiki. The main reasons for this are non-ASCII characters and special Markdown formatting in headings.

**Attention:** There are various renderers for Markdown pages (Firefox, Chrome, VSCode, Github API, ...). The slugifying rules used in these renderers differ considerably as soon as non-ASCII characters are involved!



## Recommended restrictions for header lines in QMS Wiki

In the QMS Wiki the following rules for headings should be observed:

* There should be exactly one heading on the top level (with exactly one "`#`").
* Headings (and slugified headings) should be unique on a Wiki page.
* There should be a newline before and after the heading line.
* The first character in a heading line should be a "`#`".
* The "`#`" markers should not be interrupted by spaces.
* The "`#`" marker should be followed by at least one space.
* The "`#`" marker should not be at the end of a heading.
* Special formatting, emojis as Unicode characters, and images should be avoided in headings.
* [Emoji shortcodes][emojis3] are not allowed in QMS Wiki pages and, thus, not in headings. For more information compare section [Emojis][].

**Remark:** Not all QMS Wiki pages comply with these restrictions. 

## General slugify procedure

1. Preprocess heading to handle properly special Markdown formatting (including the "`#`" markers).
1. Remove leading and trailing spaces from the cleaned heading.
1. Slugify each character of the cleaned heading. The necessary rules depend on the [Unicode category][ucd_classes] of the character.
1. Postprocess slugified heading by adding a necessary prefix.

## Preprocessing rules

* *Bold, italic, code in heading:* Remove Markdown format markers "`**, *, _`".
* *Multiple spaces in heading:* Replace several consecutive spaces with one.
* *URL in heading:* Use [slugify rules for characters][rules].
* *Link in heading:* Replace "`[text1](text2)`" or "`[text1][ref]`" with "`text1`".
* *Image link in heading:* Remove '`![text1](text2 "text3")`' or '`![text1][ref]`'.



## Slugify rules for characters

The following table describes how characters belonging to frequently used Unicode categories are handled (*slugified*) to get a correct Markdown link for the QMS Github Wiki.

**Remarks:** 

* The meaning of the Unicode category abbreviations can be found [here][ucd_classes] and [here][ucd_classes1].
* In some cases, the Unicode name of the character is shown to avoid ambiguity.
* *ASCII* in the following table means any character in the range between "`A`" and "`Z`".


| Unicode categories | Rule | Example |
|---------------|------|---------|
| No, Pe, Pf, Pi, Po, Ps, Sc, Sm, So | drop character                           | 🚚 ⟹ , & ⟹ , |
| Ll, Lo, Lt, Nd, Nl, Pc,            | character not changed                    | a ⟹ a, 3 ⟹ 3, ٣ ⟹ ٣, Ⅷ ⟹ Ⅷ (ROMAN NUMERAL EIGHT), _ ⟹ _ (LOW LINE),  ǅ ⟹ ǅ (LATIN CAPITAL LETTER D WITH SMALL LETTER Z WITH CARON)|
| Lu                                 | if ASCII, then to lower else not changed | A ⟹ a, Ž ⟹ Ž, Я ⟹ Я |
| Pd                                 | all but hyphen dropped                   | - ⟹ - (HYPHEN-MINUS)|
| Zs                                 | convert to hyphen                        | space ⟹ - (HYPHEN-MINUS) |




## Postprocessing rules

* Add "`#user-content-`" prefix to slugified header line. 

    **Remarks:** 
    
    * If the header line consists of ASCII text only, then the prefix could be shortened to "`#`". For uniform formatting, the prefix should always be used in the long form.
    * The given prefix is used in Github Wikis. Other renderers may use different prefixes.
        

## Emojis

Emojis in form of Unicode characters can be part of a heading. Some of them can also be inserted with the help of [emoji shortcodes][emojis1], i.e. text strings with a leading and a trailing colon. *Example:* instead of the "`😍`" emoji Unicode character the shortcode `:heart_eyes:` (:heart_eyes:) can be used. **Such a use of emoji shortcuts is not supported in the QMS Wiki pages**. **Reason:** QMS Wiki pages are used in the QMS offline help, too. The Markdown-to-HTML converter used for the generation of offline HTML pages is not yet capable of handling emoji shortcodes.


[emojicheatsheet]: https://github.com/ikatyang/emoji-cheat-sheet#smileys--emotion
[emojilist]:       https://gist.github.com/rxaviers/7360908


[gdal]:         http://www.gdal.org/ "GDAL referenced link"
[refimg]:       images/DocGisItemsWpt/EditDetails.png "referenced heading image"

[ucd_classes]:  http://www.unicode.org/reports/tr44/#General_Category_Values               "Description of Unicode categories"
[ucd_classes1]: http://www.unicode.org/notes/tn36/#Data                                    "Description of Unicode categories"

[atx_format]:   https://google.github.io/styleguide/docguide/style.html#atx-style-headings "Atx heading format"
[gfm]:          https://github.github.com/gfm                                              "GitHub Flavored Markdown Spec"

[emojis1]:      https://api.github.com/emojis                                              "Emoji shortcodes"
[emojis2]:      https://emojipedia.org/github                                              "Emoji shortcodes"
[emojis3]:       https://emojipedia.org/shortcodes                                          "Definition of emoji shortcode"

[rules]:        #user-content-slugify-rules-for-characters
[purpose]:      #user-content-purpose
[preprocess]:   #user-content-preprocessing-rules
[headinglinks]: #user-content-links-to-heading-examples
[emojis]:       #user-content-emojis

## Heading examples

This section is a collection of heading examples where each example text consists of characters of just one Unicode category. A [list of links][headinglinks] to these headings can be used to check the links (as mentioned [above][purpose], this succeeds only in the Github Wiki or an HTML page obtained from there!). 

Each heading consists of the abbreviation of the Unicode category followed by a colon and the proper heading example text surrounded by the character "`x`" for better visibility of the slugified heading.

The heading is followed by 

* a short description of the Unicode category,
* the original Markdown string of the header where a space is inserted between 2 consecutive characters for easier reading of the heading example text,
* the slugify rule used for the given category,
* the slugified form of the heading.

Examples for Unicode categories starting with "`X`" are added to demonstrate the [preprocessing steps][preprocess].

A [list of links to heading examples][headinglinks] can be used to check the validity of the described slugify rules.   

Some information about Unicode can be found in the following links:

* General Unicode information: https://unicodebook.readthedocs.io/unicode.html
* Categorization of Unicode characters: http://www.unicode.org/notes/tn36/
* General category values: http://www.unicode.org/reports/tr44/#General_Category_Values
* Characters in a category: https://unicodeplus.com/category



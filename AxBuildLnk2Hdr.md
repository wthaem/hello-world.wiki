



***Table of contents***

* [Building links to Markdown headings](#user-content-building-links-to-markdown-headings)
    * [Purpose](#user-content-purpose)
    * [Recommended restrictions for heading in QMS Wiki](#user-content-recommended-restrictions-for-headings-in-qms-wiki)    
    * [General slugify procedure](#user-content-general-slugify-procedure)
    * [Preprocessing rules](#user-content-preprocessing-rules)
    * [Slugify rules for characters](#user-content-slugify-rules-for-characters)    
    * [Postprocessing rules](#user-content-postprocessing-rules)
    * [Emojis](#user-content-emojis)
    * [Heading examples](#user-content-heading-examples)
    * [Links to heading examples](#user-content-links-to-heading-examples)    
    
* * * * * * * * * *




# Building links to Markdown headings

*The offline version of this page differs slightly from the QMS Wiki version!*

## Purpose

[Markdown-formatted Github Wiki][gfm] pages consist of sections and subsections. Each section starts with a heading which in the QMS Wiki must be in the [ATX format][atx_format], i.e. start with a sequence of "`#`" markers. 

This page describes a set of rules for building correct Github-compatible links to headings (so-called *slugify rules*) for QMS Wiki pages. Slightly different rule sets may result in correct Github-compatible links, too.

Slugify rules found on the Internet are typically formulated for headings consisting of ASCII characters only (English text). Such rules are not sufficient for handling headings in the QMS Wiki. The main reasons for this are non-ASCII characters and special Markdown formatting in headings.

**Attention:** There are various renderers for Markdown pages (Firefox, Chrome, VSCode, Github API, ...). The slugifying rules used in these renderers differ considerably as soon as non-ASCII characters are involved!



## Recommended restrictions for headings in QMS Wiki

In the QMS Wiki the following rules for headings should be observed:

* There should be exactly one heading on the top level (with exactly one "`#`").
* Headings (and slugified headings) should be unique on a Wiki page.
* There should be a newline before and after the heading.
* The first character in a heading should be a "`#`".
* The "`#`" markers should not be interrupted by spaces.
* The "`#`" markers should be followed by at least one space.
* The "`#`" markers should not be at the end of a heading.
* Special formatting, emojis as Unicode characters, and images should be avoided in headings.
* [Emoji shortcodes][emojis3] are not allowed in QMS Wiki pages and, thus, not in headings. For more information compare section [Emojis][].

**Remark:** Not all QMS Wiki pages comply with these restrictions. 

## General slugify procedure

1. Preprocess heading to handle properly special Markdown formatting (including the "`#`" markers).
1. Remove leading and trailing spaces from the cleaned heading.
1. Slugify each character of the cleaned heading. The necessary rules depend on the [Unicode category][ucd_classes] of the character.
1. Postprocess slugified heading by adding a necessary prefix.

## Preprocessing rules

* *Bold, italic, code in heading:* Remove Markdown format markers "```**, *, _, ` ```".
* *Multiple spaces in heading:* Replace several consecutive spaces with one.
* *URL in heading:* Use [slugify rules for characters][rules].
* *Link in heading:* Replace "`[text1](text2)`" or "`[text1][ref]`" with "`text1`".
* *Image link in heading:* Remove '`![text1](text2 "text3")`' or '`![text1][ref]`'.



## Slugify rules for characters

The following table describes how characters belonging to frequently used Unicode categories are handled (*slugified*) to get a correct Markdown link for the QMS Github Wiki.

**Remarks:** 

* The meaning of the Unicode category abbreviations can be found [here][ucd_classes] and [here][ucd_classes1].
* The Unicode category of a character can be found, e.g., [on the Internet][ucdplus].
* In some cases, the Unicode name of the character is shown to avoid ambiguity.
* *ASCII* in the following table means any character in the range between "`A`" and "`Z`".
* Unicode characters with category "`Cf`" or "`Mn`" are not visible.


| Unicode categories | Rule | Example |
|---------------|------|---------|
| Cf, No, Pe, Pf, Pi, Po, Ps, Sc, Sm, So | drop character                       | 🚚 ⟹ , & ⟹ , |
| Ll, Lo, Lt, Mn, Nd, Nl, Pc,            | character not changed                | a ⟹ a, 3 ⟹ 3, ٣ ⟹ ٣, Ⅷ ⟹ Ⅷ (ROMAN NUMERAL EIGHT), _ ⟹ _ (LOW LINE),  ǅ ⟹ ǅ (LATIN CAPITAL LETTER D WITH SMALL LETTER Z WITH CARON)|
| Lu                                 | if ASCII, then to lower else not changed | A ⟹ a, Ž ⟹ Ž, Я ⟹ Я |
| Pd                                 | all but hyphen dropped                   | - ⟹ - (HYPHEN-MINUS)|
| Zs                                 | convert to hyphen                        | space ⟹ - (HYPHEN-MINUS) |




## Postprocessing rules

* Add "`#user-content-`" prefix to slugified heading. 

    **Remarks:** 
    
    * If the heading consists of ASCII text only, then the prefix could be shortened to "`#`". For uniform formatting, the prefix should always be used in the long form.
    * The given prefix is used in Github Wikis. Other renderers may use different prefixes.
        

## Emojis

Emojis can be part of a heading. Here are a few examples: 😍, 🚚, 🌈, 🏳, 🇪, 🏳️‍🌈, 🇩🇪.

Some of them can also be inserted with the help of [emoji shortcodes][emojis1], i.e. text strings with a leading and a trailing colon. *Example:* instead of the "`😍`" emoji the shortcode `:heart_eyes:` (:heart_eyes:) can be used. **Such use of emoji shortcuts is not supported on QMS Wiki pages**. **Reason:** QMS Wiki pages are used in the QMS offline help, too. The Markdown-to-HTML converter used for the generation of offline HTML pages is not yet capable of handling emoji shortcodes.

Emojis are defined by one or several Unicode characters (code points). In the following, the notion *code point* is preferred because not all Unicode characters mentioned are visible ones.

These emojis are defined by one code point:

* 😍: SMILING FACE WITH HEART-SHAPED EYES, category: So
* 🚚: DELIVERY TRUCK, category: So
* 🌈: RAINBOW, category: So
* 🏳: WAVING WHITE FLAG, category: So 
* 🇪: REGIONAL INDICATOR SYMBOL LETTER E, category: So


These emojis are defined by a combination of several code points:

* 🏳️‍🌈: WAVING WHITE FLAG + VARIATION SELECTOR-16 + ZERO WIDTH JOINER + RAINBOW, categories: So + Mn + Cf + So
* 🇩🇪: REGIONAL INDICATOR SYMBOL LETTER D + REGIONAL INDICATOR SYMBOL LETTER E, categories: So + So

The described properties of emojis (and Unicode characters in general) can be found, e.g., on the [Internet][ucdplus].

An emoji in a heading is slugified by slugifying each of the code points (characters) of which it is composed. Finding the code points is somewhat awkward. This is another reason why emojis should not be used in headings. 

**Hint:** As mentioned [above][rules], Unicode characters belonging to category "`Mn`" are not changed when slugified. Thus, the invisible character "`VARIATION SELECTOR-16`" belonging to code point "`U+FE0F`" is slugified to itself, and because it is not an ASCII character it must be URL-escaped in a link resulting in "`%EF%B8%8F`" (compare HTML source code of [example "`Xf`"][Xf], too).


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
[emojis3]:      https://emojipedia.org/shortcodes                                          "Definition of emoji shortcode"

[ucdplus]:      https://unicodeplus.com/                                                   "Properties of unicode characters"

[rules]:        #user-content-slugify-rules-for-characters
[purpose]:      #user-content-purpose
[preprocess]:   #user-content-preprocessing-rules
[headinglinks]: #user-content-links-to-heading-examples
[emojis]:       #user-content-emojis

## Heading examples

This section is a collection of heading examples where each example text consists of characters of just one Unicode category (exception: categories starting with "`X`"). A [list of links][headinglinks] to these headings can be used to check the links (as mentioned [above][purpose], this succeeds only in the Github Wiki or an HTML page obtained from there!). 

Each heading consists of the abbreviation of the Unicode category followed by a colon and the proper heading example text surrounded by the character "`x`" for better visibility of the slugified heading.

The heading is followed by 

* a short description of the Unicode category,
* the original Markdown string of the heading where a space is inserted between 2 consecutive characters for easier identification of single characters (pay attention to biddirectional text in some cases!),
* the slugify rule used for the given category,
* the slugified form of the heading,
* if non-ASCII characters in heading: the %-escaped form of the slugified heading (helps to identify invisible characters).

Examples for Unicode categories starting with "`X`" are added to demonstrate the [preprocessing steps][preprocess].

A [list of links to heading examples][headinglinks] can be used to check the validity of the described slugify rules.   

Some information about Unicode can be found in the following links:

* General Unicode information: https://unicodebook.readthedocs.io/unicode.html
* Categorization of Unicode characters: http://www.unicode.org/notes/tn36/
* General category values: http://www.unicode.org/reports/tr44/#General_Category_Values
* Characters in a category: https://unicodeplus.com/category


### Ll: xabcßàäçèìřглнёաենրւևx
            
* UCD category: Lowercase letter
* MD heading (spaced): `x a b c ß à ä ç è ì ř г л н ё ա ե ն ր ւ և x`
* Slugify rule: no change
* Slugified: `#user-content-ll-xabcßàäçèìřглнёաենրւևx` 
* %-escaped: `#user-content-ll-xabc%C3%9F%C3%A0%C3%A4%C3%A7%C3%A8%C3%AC%C5%99%D0%B3%D0%BB%D0%BD%D1%91%D5%A1%D5%A5%D5%B6%D6%80%D6%82%D6%87x`

### Lo: xºשׂאשሙሌ度ǂǃٮٯx
            
* UCD category: Other letter (without upper-/lowercase variant)
* MD heading (spaced): `x º שׂ א ש ሙ ሌ 度 ǂ ǃ ٮ ٯ x`
* Slugify rule: no change
* Slugified: `#user-content-lo-xºשׂאשሙሌ度ǂǃٮٯx` 
* %-escaped: `#user-content-lo-x%C2%BA%EF%AC%AB%D7%90%D7%A9%E1%88%99%E1%88%8C%E5%BA%A6%C7%82%C7%83%D9%AE%D9%AFx`

### Lt: xᾏǅǈǋx
            
* UCD category: Titlecase letter
* MD heading (spaced): `x ᾏ ǅ ǈ ǋ x`
* Slugify rule: no change
* Slugified: `#user-content-lt-xᾏǅǈǋx` 
* %-escaped: `#user-content-lt-x%E1%BE%8F%C7%85%C7%88%C7%8Bx`

### Lu: xAÁÄÇČЯԵΩ𝔊x
            
* UCD category: Uppercase letter
* MD heading (spaced): `x A Á Ä Ç Č Я Ե Ω 𝔊 x`
* Slugify rule: ASCII to lower
* Slugified: `#user-content-lu-xaÁÄÇČЯԵΩ𝔊x` 
* %-escaped: `#user-content-lu-xa%C3%81%C3%84%C3%87%C4%8C%D0%AF%D4%B5%E2%84%A6%F0%9D%94%8Ax`

### Nd: x01234𝟓𝟘0٠١٢٣٤٥٦x
            
* UCD category: Decimal digit
* MD heading (spaced): `x 0 1 2 3 4 𝟓 𝟘 0 ٠ ١ ٢ ٣ ٤ ٥ ٦ x`
* Slugify rule: no change
* Slugified: `#user-content-nd-x01234𝟓𝟘0٠١٢٣٤٥٦x` 
* %-escaped: `#user-content-nd-x01234%F0%9D%9F%93%F0%9D%9F%980%D9%A0%D9%A1%D9%A2%D9%A3%D9%A4%D9%A5%D9%A6x`

### Nl: xⅧⅲⅷⅠⅡⅢⅣⅤⅥⅦx
            
* UCD category: Number (Letter)
* MD heading (spaced): `x Ⅷ ⅲ ⅷ Ⅰ Ⅱ Ⅲ Ⅳ Ⅴ Ⅵ Ⅶ x`
* Slugify rule: no change
* Slugified: `#user-content-nl-xⅧⅲⅷⅠⅡⅢⅣⅤⅥⅦx` 
* %-escaped: `#user-content-nl-x%E2%85%A7%E2%85%B2%E2%85%B7%E2%85%A0%E2%85%A1%E2%85%A2%E2%85%A3%E2%85%A4%E2%85%A5%E2%85%A6x`

### No: x⁰²³⁴፲₄⑥⑵¼½¾⁰⁴x
            
* UCD category: Number (Other)
* MD heading (spaced): `x ⁰ ² ³ ⁴ ፲ ₄ ⑥ ⑵ ¼ ½ ¾ ⁰ ⁴ x`
* Slugify rule: all dropped
* Slugified: `#user-content-no-xx` 

### Pc: x__x
            
* UCD category: Punctuation (connector)
* MD heading (spaced): `x _ _ x`
* Slugify rule: no change
* Slugified: `#user-content-pc-x__x` 

### Pd: x-־᐀᠆‐‑x
            
* UCD category: Punctuation (Dash)
* MD heading (spaced): `x - ־ ᐀ ᠆ ‐ ‑ x`
* Slugify rule: all but hyphen dropped
* Slugified: `#user-content-pd-x-x` 

### Pe: x)])]}⌉⌋〉❩❫❭❯❱❳❵⟧⟩⟫x
            
* UCD category: Punctuation, (Close)
* MD heading (spaced): `x ) ] ) ] } ⌉ ⌋ 〉 ❩ ❫ ❭ ❯ ❱ ❳ ❵ ⟧ ⟩ ⟫ x`
* Slugify rule: all dropped
* Slugified: `#user-content-pe-xx` 

### Pf: x»’”⸡x
            
* UCD category: Punctuation (Final quote)
* MD heading (spaced): `x » ’ ” ⸡ x`
* Slugify rule: all dropped
* Slugified: `#user-content-pf-xx` 

### Pi: x««‘‛“‟‹x
            
* UCD category: Punctuation (Initial quote)
* MD heading (spaced): `x « « ‘ ‛ “ ‟ ‹ x`
* Slugify rule: all dropped
* Slugified: `#user-content-pi-xx` 

### Po: x!"#%&',./:;?@\¡¿*x
            
* UCD category: Punctuation (Other)
* MD heading (spaced): `x ! " # % & ' , . / : ; ? @ \ ¡ ¿ * x`
* Slugify rule: all dropped
* Slugified: `#user-content-po-xx` 

### Ps: x([([{⌈⌊〈❨❪❬❮❰❲❴⟦⟨⟪x
            
* UCD category: Punctuation (Open)
* MD heading (spaced): `x ( [ ( [ { ⌈ ⌊ 〈 ❨ ❪ ❬ ❮ ❰ ❲ ❴ ⟦ ⟨ ⟪ x`
* Slugify rule: all dropped
* Slugified: `#user-content-ps-xx` 

### Sc: x£₤€₽￥$¢£¤¥֏x
            
* UCD category: Symbol (Currency)
* MD heading (spaced): `x £ ₤ € ₽ ￥ $ ¢ £ ¤ ¥ ֏ x`
* Slugify rule: all dropped
* Slugified: `#user-content-sc-xx` 

### Sm: x+<=>|→⇔∈℘⅀∀∃∄∆∇∉x
            
* UCD category: Symbol (Math)
* MD heading (spaced): `x + < = > | → ⇔ ∈ ℘ ⅀ ∀ ∃ ∄ ∆ ∇ ∉ x`
* Slugify rule: all dropped
* Slugified: `#user-content-sm-xx` 

### So: x©™↘⇨⏻►⚙✔✘𝄞👍😁😩🚚🌈🏳x
            
* UCD category: Symbol (Other)
* MD heading (spaced): `x © ™ ↘ ⇨ ⏻ ► ⚙ ✔ ✘ 𝄞 👍 😁 😩 🚚 🌈 🏳 x`
* Slugify rule: all dropped
* Slugified: `#user-content-so-xx` 

### Xa: xMarkdown highlighting: _Italic_ and **bold** and `code` in headingx
            
* UCD category: Markdown highlighting (no UCD cat.)
* MD heading (spaced): `x M a r k d o w n   h i g h l i g h t i n g :   _ I t a l i c _   a n d   * * b o l d * *   a n d   ` c o d e `   i n   h e a d i n g x`
* Slugify rule: remove format markers
* Slugified: `#user-content-xa-xmarkdown-highlighting-italic-and-bold-and-code-in-headingx` 

### Xb: xMarkdown image link: ![Image text](images/DocGisItemsWpt/EditDetails.png "heading image") or ![Reference image text][refimg]x
            
* UCD category: Markdown image link (no UCD cat.)
* MD heading (spaced): `x M a r k d o w n   i m a g e   l i n k :   ! [ I m a g e   t e x t ] ( i m a g e s / D o c G i s I t e m s W p t / E d i t D e t a i l s . p n g   " h e a d i n g   i m a g e " )   o r   ! [ R e f e r e n c e   i m a g e   t e x t ] [ r e f i m g ] x`
* Slugify rule: completely drop image link
* Slugified: `#user-content-xb-xmarkdown-image-link--or-x` 

### Xc: xURL in heading: http://www.gdal.org/x
            
* UCD category: URL in heading (no UCD cat.)
* MD heading (spaced): `x U R L   i n   h e a d i n g :   h t t p : / / w w w . g d a l . o r g / x`
* Slugify rule: use slugify rules for characters
* Slugified: `#user-content-xc-xurl-in-heading-httpwwwgdalorgx` 

### Xd: xMarkdown link: [Link text](http://www.gdal.org/ "GDAL link") or [Reference link text][gdal] x
            
* UCD category: Markdown link (no UCD cat.)
* MD heading (spaced): `x M a r k d o w n   l i n k :   [ L i n k   t e x t ] ( h t t p : / / w w w . g d a l . o r g /   " G D A L   l i n k " )   o r   [ R e f e r e n c e   l i n k   t e x t ] [ g d a l ]   x`
* Slugify rule: keep link text only
* Slugified: `#user-content-xd-xmarkdown-link-link-text-or-reference-link-text-x` 

### Xe: xSingle UCD character emojis: 😍🚚🌈🏳🇪x
            
* UCD category: Single UCD character emojis
* MD heading (spaced): `x S i n g l e   U C D   c h a r a c t e r   e m o j i s :   😍 🚚 🌈 🏳 🇪 x`
* Slugify rule: use slugify rules for characters
* Slugified: `#user-content-xe-xsingle-ucd-character-emojis-x` 

### Xf: xMultiple UCD character emojis: 🏳️‍🌈🇩🇪x
            
* UCD category: Multiple UCD character emojis
* MD heading (spaced): `x M u l t i p l e   U C D   c h a r a c t e r   e m o j i s :   🏳 ️ ‍ 🌈 🇩 🇪 x`
* Slugify rule: use slugify rules for characters
* Slugified: `#user-content-xf-xmultiple-ucd-character-emojis-️x` 
* %-escaped: `#user-content-xf-xmultiple-ucd-character-emojis-%EF%B8%8Fx`

### Zs: x  x
            
* UCD category: Space, Separator
* MD heading (spaced): `x     x`
* Slugify rule: replace by hyphen
* Slugified: `#user-content-zs-x--x` 



## Links to heading examples

* [Ll: Lowercase letter][Ll]
* [Lo: Other letter (without upper-/lowercase variant)][Lo]
* [Lt: Titlecase letter][Lt]
* [Lu: Uppercase letter][Lu]
* [Nd: Decimal digit][Nd]
* [Nl: Number (Letter)][Nl]
* [No: Number (Other)][No]
* [Pc: Punctuation (connector)][Pc]
* [Pd: Punctuation (Dash)][Pd]
* [Pe: Punctuation, (Close)][Pe]
* [Pf: Punctuation (Final quote)][Pf]
* [Pi: Punctuation (Initial quote)][Pi]
* [Po: Punctuation (Other)][Po]
* [Ps: Punctuation (Open)][Ps]
* [Sc: Symbol (Currency)][Sc]
* [Sm: Symbol (Math)][Sm]
* [So: Symbol (Other)][So]
* [Xa: Markdown highlighting (no UCD cat.)][Xa]
* [Xb: Markdown image link (no UCD cat.)][Xb]
* [Xc: URL in heading (no UCD cat.)][Xc]
* [Xd: Markdown link (no UCD cat.)][Xd]
* [Xe: Single UCD character emojis][Xe]
* [Xf: Multiple UCD character emojis][Xf]
* [Zs: Space, Separator][Zs]


[Ll]: #user-content-ll-xabcßàäçèìřглнёաենրւևx
[Lo]: #user-content-lo-xºשׂאשሙሌ度ǂǃٮٯx
[Lt]: #user-content-lt-xᾏǅǈǋx
[Lu]: #user-content-lu-xaÁÄÇČЯԵΩ𝔊x
[Nd]: #user-content-nd-x01234𝟓𝟘0٠١٢٣٤٥٦x
[Nl]: #user-content-nl-xⅧⅲⅷⅠⅡⅢⅣⅤⅥⅦx
[No]: #user-content-no-xx
[Pc]: #user-content-pc-x__x
[Pd]: #user-content-pd-x-x
[Pe]: #user-content-pe-xx
[Pf]: #user-content-pf-xx
[Pi]: #user-content-pi-xx
[Po]: #user-content-po-xx
[Ps]: #user-content-ps-xx
[Sc]: #user-content-sc-xx
[Sm]: #user-content-sm-xx
[So]: #user-content-so-xx
[Xa]: #user-content-xa-xmarkdown-highlighting-italic-and-bold-and-code-in-headingx
[Xb]: #user-content-xb-xmarkdown-image-link--or-x
[Xc]: #user-content-xc-xurl-in-heading-httpwwwgdalorgx
[Xd]: #user-content-xd-xmarkdown-link-link-text-or-reference-link-text-x
[Xe]: #user-content-xe-xsingle-ucd-character-emojis-x
[Xf]: #user-content-xf-xmultiple-ucd-character-emojis-️x
[Zs]: #user-content-zs-x--x

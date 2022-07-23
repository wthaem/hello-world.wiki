

ddd [heading ids](#MyHeading)

ddd [heading ikjkjjkds](#MyHeading1)


# Building links to Markdown headings

## Purpose

Markdown-formatted Wiki pages consist of sections and subsections. Each section starts with a heading which in the QMS Wiki must be in the [atx format][atx_format], i.e. start with one or several "`#`" characters. 

This page describes rules for building correct Github-compatible links to headings (so-called slugify rules) for QMS Wiki pages. 

Slugify rules found in the Internet are typically formulated for headings consisting of ASCII characters only (English text). Such rules are not sufficient for handling headings in the QMS Wiki. The main reasons for this are non-ASCII characters and special Markdown formatting in headings.

**Attention:** There are various renderers for Markdown pages (Firefox, Chrome, VSCode, Github API, ...). The slugifying rules for these renderers differ considerably as soon as non-ASCII characters are involved!


https://markdown-all-in-one.github.io/docs/specs/slugify/azure-devops.html#overview


## Recommended restrictions for header lines in QMS Wiki

In the QMS Wiki the following rules for headings should be observed:

* There should be exactly one heading on the top level (with exactly one "`#`").
* Headings should be unique on a Wiki page.
* There should be a a newline before and after the heading.
* The first character in a heading should be a "`#`".
* The "`#`" delimiter should be followed by at least one space.
* The "`#`" delimiter should not be at the end of a heading.
* Special formatting, emojis, and images should be avoided in headings.

As mentioned above, not all QMS Wiki pages comply to these restrictions. 

## General slugify procedure

* Preprocess heading to remove properly special Markdown formatting (including the "`#`" markers).
* Remove leading and trailing spaces from the cleaned heading.
* Slugify each character of the cleaned heading. The necessary rules mainly depend on the Unicode category of a character.
* Postprocess slugified heading by adding a necessary prefix.

## Preprocessing rules

* *Bold, italic, code in heading:* Remove Markdown format markers "`**, *, _`".
* *Multiple spaces in heading:* Replace several consecutive spaces by one.
* *URL in heading:* Use [slugify rules for characters][rules].
* *Link in heading:* Replace "`[text1](text2)`" with "`text1`".
* *Image link in heading:* Remove "`![text1](text2)`".



## Slugify rules for characters

The following table describes how characters belonging to frequently used Unicode categories are handled (slugified) to get a correct Markdown link for the QMS Github Wiki.

**Remark:** The meaning of the Unicode category abbreviations can be found [here][ucd_classes] and [here][ucd_classes1].


| Unicode categories | Rule | Example |
|---------------|------|---------|
| Cf, No, Pe, Pf, Pi, Po, Ps, Sc, Sk, Sm, So | drop character | 🚚 ===> , & ===> , |
| Ll, Lo, Lt, Mn, Nd, Nl, Pc,    | character not changed | a ==> a, 3 ===> 3, ٣ ===> ٣ |
| Lu            | if ASCII, then to lower else not changed | A ==> a, Ž ===> Ž, Я ===> Я |
| Pd            | all but hyphen dropped | _ ===> _ |
| Zs            | convert to hyphen | space ===> - |




## Postprocessing rules

* Add "`#user-content-`" prefix to slugified header line. 

    **Remarks:** 
    
    * If the header line consists of ASCII text only, then the prefix could be shortened to "`#`". For uniform formatting the prefix should be always used in the long form.
    * The given prefix is used in Github Wikis. Other renderers may use different prefixes.
        

## Emojis

Emojis can be part of a heading. Some of them can be inserted with the help of emoji shortcodes, i.e. text strings with a leading and a trailing colon. *Example:* instead of  the  "`😍`" emoji the shortcode `:heart_eyes:` (:heart_eyes:) can be used.

Emoji shortcode lists for Github can be found [here][emojis1] and [here][emojis2].

If an emoji shortcode is part of a heading, then each character of this shortcode is slugified as described in section ["Slugify rules for characters"][rules]

https://github.com/ikatyang/emoji-cheat-sheet#smileys--emotion

https://gist.github.com/rxaviers/7360908


Github specific keywords
Composition
grapheme vs. character vs. code point


## Heading examples

This section is a collection of heading examples where each heading text consists of characters of just one Unicode category. A [list of links][extoc] to these headings can be used to check the links.

Each heading is followed by 

* the original Markdown string of the header where between 2 consecutive characters a space is inserted for easier reading of the heading string and by
* the slugified form of the heading.

An "`x`" is added as leading and trailing character for better visualisation of the proper example string.

http://www.unicode.org/notes/tn36/#Data

http://www.unicode.org/reports/tr44/#General_Category_Values

https://www.unicode.org/reports/tr44/#UCD_in_XML

https://unicodeplus.com/category  character list per category

https://unicodebook.readthedocs.io/definitions.html

TestLinks_Github.md



    
**Letter (L):**

[Lu] 	Letter, Uppercase|xAÁÄÇČЯԵΩ𝔊x
[Ll] 	Letter, Lowercase |xaáäçčяեx
[Lo] 	Letter, Other|xºשׂאשሙሌ度ǂǃٮٯx
[Lt] 	Letter, Titlecase|xᾏǅǈǋx

### Lu: xAÁÄÇČЯԵΩ𝔊x
            
* category description: lowercase letter
* MD heading (spaced): `x A Á Ä Ç Č Я Ե Ω 𝔊 x`
* Slugified: `user-content-lu-xaÁÄÇČЯԵΩ𝔊x`



* (Lu)[Lu]


[Lu]: #user-content-lu-xaÁÄÇČЯԵΩ𝔊x


**Mark (M):**

[Mn] 	Mark, Nonspacing|xàáâãx

**Number (N):**

[Nd] 	Number, Decimal Digit|x123𝟘٣٤٥x
[Nl] 	Number, Letter|xⅧⅲⅷⅵⅶx
[No] 	Number, Other|x²³¾፲₄⑥⑵x

**Punctuation (P):**

[Pd] 	Punctuation, Dash|x--־᐀᠆‐‑x
[Pe] 	Punctuation, Close|x)])]}x
[Pf] 	Punctuation, Final quote|x»»’”›x
[Pi] 	Punctuation, Initial quote|x««‘‛“‟‹x
[Po] 	Punctuation, Other|x!"#%&',./:;?@\¡¿x
[Ps] 	Punctuation, Open|x([([{x

**Symbol (S):**

[Sc] 	Symbol, Currency|x£₤€₽￥$x
[Sm] 	Symbol, Math|x+<=>|→⇔∈¬∃∄∅∆∇x
[So] 	Symbol, Other|x©™↘⇨►⚙✔✘👍😁😩🚚🌈x

**Separator (Z):**

[Zs] 	Separator, Space|x x

**Others:**


### Ll: xabcßàäçèìřглнёաենրւևx
            
* UCD category: lowercase letters
* MD heading (spaced): `x a b c ß à ä ç è ì ř г л н ё ա ե ն ր ւ և x`
* Slugified: `user-content-ll-xabcßàäçèìřглнёաենրւևx`

### Lo: xךכלםמןנסעףפץצקרשx
            
* UCD category: other letters
* MD heading (spaced): `x ך כ ל ם מ ן נ ס ע ף פ ץ צ ק ר ש x`
* Slugified: `user-content-lo-xךכלםמןנסעףפץצקרשx`

### Lu: xAÁÄÇČЯԵΩ𝔊x
            
* UCD category: uppercase letter
* MD heading (spaced): `x A Á Ä Ç Č Я Ե Ω 𝔊 x`
* Slugified: `user-content-lu-xaÁÄÇČЯԵΩ𝔊x`

### Nd: x01234𝟓𝟘0٠١٢٣٤٥٦x
            
* UCD category: decimal digits
* MD heading (spaced): `x 0 1 2 3 4 𝟓 𝟘 0 ٠ ١ ٢ ٣ ٤ ٥ ٦ x`
* Slugified: `user-content-nd-x01234𝟓𝟘0٠١٢٣٤٥٦x`

### Nl: xⅧⅲⅷⅠⅡⅢⅣⅤⅥⅦx
            
* UCD category: Number (letter)
* MD heading (spaced): `x Ⅷ ⅲ ⅷ Ⅰ Ⅱ Ⅲ Ⅳ Ⅴ Ⅵ Ⅶ x`
* Slugified: `user-content-nl-xⅧⅲⅷⅠⅡⅢⅣⅤⅥⅦx`

### No: x²³¾፲₄⑥⑵¼½¾⁰⁴⁵⁶⁷⁸⁹x
            
* UCD category: Number (Other)
* MD heading (spaced): `x ² ³ ¾ ፲ ₄ ⑥ ⑵ ¼ ½ ¾ ⁰ ⁴ ⁵ ⁶ ⁷ ⁸ ⁹ x`
* Slugified: `user-content-no-xx`

### Pe: x)])]}⌉⌋〉❩❫❭❯❱❳❵⟧⟩⟫x
            
* UCD category: Punctuation, (Close)
* MD heading (spaced): `x ) ] ) ] } ⌉ ⌋ 〉 ❩ ❫ ❭ ❯ ❱ ❳ ❵ ⟧ ⟩ ⟫ x`
* Slugified: `user-content-pe-xx`

### Pf: x»’”⸡x
            
* UCD category: Punctuation (Final quote)
* MD heading (spaced): `x » ’ ” ⸡ x`
* Slugified: `user-content-pf-xx`

### Pi: x«⸠x
            
* UCD category: Punctuation (Initial quote)
* MD heading (spaced): `x « ⸠ x`
* Slugified: `user-content-pi-xx`

### Po: x!"#%&',./:;?@\¡¿**!"#%x
            
* UCD category: Punctuation (Other)
* MD heading (spaced): `x ! " # % & ' , . / : ; ? @ \ ¡ ¿ * * ! " # % x`
* Slugified: `user-content-po-xx`

### Ps: x([([{⌈⌊〈❨❪❬❮❰❲❴⟦⟨⟪⟬⟮⦃⦅x
            
* UCD category: Punctuation (Open)
* MD heading (spaced): `x ( [ ( [ { ⌈ ⌊ 〈 ❨ ❪ ❬ ❮ ❰ ❲ ❴ ⟦ ⟨ ⟪ ⟬ ⟮ ⦃ ⦅ x`
* Slugified: `user-content-ps-xx`

### Sc: x£₤€₽￥$¢£¤¥֏x
            
* UCD category: Symbol (Currency)
* MD heading (spaced): `x £ ₤ € ₽ ￥ $ ¢ £ ¤ ¥ ֏ x`
* Slugified: `user-content-sc-xx`

### Sk: x¨🏼^˂˃˄˅x
            
* UCD category: Symbol (Modifier)
* MD heading (spaced): `x ¨ 🏼 ^ ˂ ˃ ˄ ˅ x`
* Slugified: `user-content-sk-xx`

### Sm: x+<=>|→⇔∈℘⅀∀∃∄∆∇∉x
            
* UCD category: Symbol (Math)
* MD heading (spaced): `x + < = > | → ⇔ ∈ ℘ ⅀ ∀ ∃ ∄ ∆ ∇ ∉ x`
* Slugified: `user-content-sm-xx`

### So: x©™↘⇨⏻►⚙✔✘𝄞👍😁😩🚚🌈🏳x
            
* UCD category: Symbol (Other)
* MD heading (spaced): `x © ™ ↘ ⇨ ⏻ ► ⚙ ✔ ✘ 𝄞 👍 😁 😩 🚚 🌈 🏳 x`
* Slugified: `user-content-so-xx`

### Zs: x  x
            
* UCD category: ???????
* MD heading (spaced): `x     x`
* Slugified: `user-content-zs-x--x`



TOC

* (Ll)[Ll]
* (Lo)[Lo]
* (Lu)[Lu]
* (Nd)[Nd]
* (Nl)[Nl]
* (No)[No]
* (Pe)[Pe]
* (Pf)[Pf]
* (Pi)[Pi]
* (Po)[Po]
* (Ps)[Ps]
* (Sc)[Sc]
* (Sk)[Sk]
* (Sm)[Sm]
* (So)[So]
* (Zs)[Zs]


[Ll]: #user-content-ll-xabcßàäçèìřглнёաենրւևx
[Lo]: #user-content-lo-xךכלםמןנסעףפץצקרשx
[Lu]: #user-content-lu-xaÁÄÇČЯԵΩ𝔊x
[Nd]: #user-content-nd-x01234𝟓𝟘0٠١٢٣٤٥٦x
[Nl]: #user-content-nl-xⅧⅲⅷⅠⅡⅢⅣⅤⅥⅦx
[No]: #user-content-no-xx
[Pe]: #user-content-pe-xx
[Pf]: #user-content-pf-xx
[Pi]: #user-content-pi-xx
[Po]: #user-content-po-xx
[Ps]: #user-content-ps-xx
[Sc]: #user-content-sc-xx
[Sk]: #user-content-sk-xx
[Sm]: #user-content-sm-xx
[So]: #user-content-so-xx
[Zs]: #user-content-zs-x--x




## Links to heading examples

* [Category Lu][catlu]
   

[ucd_classes]:  http://www.unicode.org/reports/tr44/#General_Category_Values               "Description of Unicode categories"
[ucd_classes1]: http://www.unicode.org/notes/tn36/#Data                                    "Description of Unicode categories"

[atx_format]:   https://google.github.io/styleguide/docguide/style.html#atx-style-headings "Atx heading format"

[emojis1]:      https://api.github.com/emojis                                              "Emoji shortcodes"
[emojis2]:      https://emojipedia.org/github                                              "Emoji shortcodes"

[rules]:        #user-content-slugify-rules-for-characters
[extoc]:        #user-content-links-to-heading-examples
   
[catlu]:        #user-content-.....   
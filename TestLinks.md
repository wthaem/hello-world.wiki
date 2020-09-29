
[Prev](DocHandleGpxFiles) (Handle GPX and QMS files) | [Home](Home) | [Manual](DocMain) | [Index](AxAdvIndex) | (Tracks, Waypoints & Co) [Next](DocGisItems)
- - -
 
***Table of contents***
    
* [Test of strangely formatted headers](#test-of-strangely-formatted-headers)
    * [Wiki:   0001ASCII--header  with-several__spaces_and characters to delete: #&%  _-# end](#0001ascii--header--with-several__spaces_and-characters-to-delete---_--end)
    * [Chrome: 0001ASCII--header  with-several__spaces_and characters to delete: #&%  _-# end](#0001ascii--header--with-several__spaces_and-characters-to-delete---_--end)
    * [Wiki:   0102German umlauts in header: ÄÖÜäöüß should work](#user-content-0102german-umlauts-in-header-ÄÖÜäöüß-should-work)
    * [Chrome: 0102German umlauts in header: ÄÖÜäöüß should work](#0102german-umlauts-in-header-ÄÖÜäöüß-should-work)
    * [Wiki:   0203Spanish characters: áÄäéíñóöúü should work too](#user-content-0203spanish-characters-áÄäéíñóöúü-should-work-too)
    * [Chrome: 0203Spanish characters: áÄäéíñóöúü should work too](#0203spanish-characters-áÄäéíñóöúü-should-work-too)
    * [Wiki:   0304Czech and Polish: Łódź-Počasí-Paměť národa](#user-content-0304czech-and-polish-Łódź-počasí-paměť-národa)
    * [Chrome: 0304Czech and Polish: Łódź-Počasí-Paměť národa](#0304czech-and-polish-Łódź-počasí-paměť-národa)
    * [Wiki:   0405Загрузка файлов из Интернета](#user-content-0405Загрузка-файлов-из-Интернета)
    * [Chrome: 0405Загрузка файлов из Интернета](#0405Загрузка-файлов-из-Интернета)
    * [Wiki:   0506Cyrillic_text: Загрузка файлов из Интернета](#user-content-0506cyrillic_text-Загрузка-файлов-из-Интернета)
    * [Chrome: 0506Cyrillic_text: Загрузка файлов из Интернета](#0506cyrillic_text-Загрузка-файлов-из-Интернета)
    * [Wiki:   0607Armenian:  Erevan : Երևան - Երեւան](#user-content-0607armenian--erevan--Երևան---Երեւան)
    * [Chrome: 0607Armenian:  Erevan : Երևան - Երեւան](#0607armenian--erevan--Երևան---Երեւան)
    * [Wiki:   0708²³º](#0708º)
    * [Chrome: 0708²³º](#0708²³º)
    * [Wiki:   08090-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё](#08090-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё)
    * [Chrome: 08090-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё](#08090-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё)
    * [Wiki:   0910А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ](#user-content-0910А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ)
    * [Chrome: 0910А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ](#0910А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ)
    * [Wiki:   1011xxx  А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx](#user-content-1011xxx--А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžёº--xxx)
    * [Chrome: 1011xxx  А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx](#1011xxx--А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё²³º--xxx)
    * [Wiki:   1112![EditDetails](images/DocGisItemsWpt/EditDetails.png) View / Edit Details](#1112editdetails-view--edit-details)
    * [Chrome: 1112![EditDetails](images/DocGisItemsWpt/EditDetails.png) View / Edit Details](#1112editdetails-view--edit-details)
    * [Wiki:   1213C1.) Compile the GDAL library, http://www.gdal.org/](#1213c1-compile-the-gdal-library-httpwwwgdalorg)
    * [Chrome: 1213C1.) Compile the GDAL library, http://www.gdal.org/](#1213c1-compile-the-gdal-library-httpwwwgdalorg)
    * [Wiki:   1314The _Markdown_ Language](#1314the-_markdown_-language)
    * [Chrome: 1314The _Markdown_ Language](#1314the-_markdown_-language)
    * [Wiki:   1415The `markdown` language in action](#1415the-markdown-language-in-action)
    * [Chrome: 1415The `markdown` language in action](#1415the-markdown-language-in-action)
    * [Wiki:   1516xxx lowercase links А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx](#user-content-1516xxx-lowercase-links-А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžёº--xxx)
    * [Chrome: 1516xxx lowercase links А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx](#1516xxx-lowercase-links-А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё²³º--xxx)
    * [Wiki:   1617xxx encoded links А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx](#user-content-1617xxx-encoded-links-А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžёº--xxx)
    * [Chrome: 1617xxx encoded links А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx](#1617xxx-encoded-links-А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё²³º--xxx)
    * [Wiki:   1718onlyalpha²³º](#1718onlyalphaº)
    * [Chrome: 1718onlyalpha²³º](#1718onlyalpha²³º)
    * [Wiki:   1819onlyalphaencoded²³º](#1819onlyalphaencodedº)
    * [Chrome: 1819onlyalphaencoded²³º](#1819onlyalphaencoded²³º)


* * * * * * * * * *
 
# Test of strangely formatted headers


xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx
## 0001ASCII--header  with-several__spaces_and characters to delete: #&%  _-# end

~~~
Header:
01ASCII--header  with-several__spaces_and characters to delete: #&%  _-# end
 Wiki link:
0001ascii--header--with-several__spaces_and-characters-to-delete---_--end
 Chrome link:
0001ascii--header--with-several__spaces_and-characters-to-delete---_--end
 ~~~

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx
## 0102German umlauts in header: ÄÖÜäöüß should work

~~~
Header:
02German umlauts in header: ÄÖÜäöüß should work
 Wiki link:
user-content-0102german-umlauts-in-header-ÄÖÜäöüß-should-work
 Chrome link:
0102german-umlauts-in-header-ÄÖÜäöüß-should-work
 ~~~

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx
## 0203Spanish characters: áÄäéíñóöúü should work too

~~~
Header:
03Spanish characters: áÄäéíñóöúü should work too
 Wiki link:
user-content-0203spanish-characters-áÄäéíñóöúü-should-work-too
 Chrome link:
0203spanish-characters-áÄäéíñóöúü-should-work-too
 ~~~

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx
## 0304Czech and Polish: Łódź-Počasí-Paměť národa

~~~
Header:
04Czech and Polish: Łódź-Počasí-Paměť národa
 Wiki link:
user-content-0304czech-and-polish-Łódź-počasí-paměť-národa
 Chrome link:
0304czech-and-polish-Łódź-počasí-paměť-národa
 ~~~

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx
## 0405Загрузка файлов из Интернета

~~~
Header:
05Загрузка файлов из Интернета
 Wiki link:
user-content-0405Загрузка-файлов-из-Интернета
 Chrome link:
0405Загрузка-файлов-из-Интернета
 ~~~

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx
## 0506Cyrillic_text: Загрузка файлов из Интернета

~~~
Header:
06Cyrillic_text: Загрузка файлов из Интернета
 Wiki link:
user-content-0506cyrillic_text-Загрузка-файлов-из-Интернета
 Chrome link:
0506cyrillic_text-Загрузка-файлов-из-Интернета
 ~~~

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx
## 0607Armenian:  Erevan : Երևան - Երեւան

~~~
Header:
07Armenian:  Erevan : Երևան - Երեւան
 Wiki link:
user-content-0607armenian--erevan--Երևան---Երեւան
 Chrome link:
0607armenian--erevan--Երևան---Երեւան
 ~~~

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx
## 0708²³º

~~~
Header:
08²³º
 Wiki link:
0708º
 Chrome link:
0708²³º
 ~~~

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx
## 08090-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё

~~~
Header:
090-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё
 Wiki link:
08090-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё
 Chrome link:
08090-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё
 ~~~

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx
## 0910А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ

~~~
Header:
10А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ
 Wiki link:
user-content-0910А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ
 Chrome link:
0910А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ
 ~~~

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx
## 1011xxx  А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx

~~~
Header:
11xxx  А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx
 Wiki link:
user-content-1011xxx--А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžёº--xxx
 Chrome link:
1011xxx--А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё²³º--xxx
 ~~~

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx
## 1112![EditDetails](images/DocGisItemsWpt/EditDetails.png) View / Edit Details

~~~
Header:
12![EditDetails](images/DocGisItemsWpt/EditDetails.png) View / Edit Details
 Wiki link:
1112editdetails-view--edit-details
 Chrome link:
1112editdetails-view--edit-details
 ~~~

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx
## 1213C1.) Compile the GDAL library, http://www.gdal.org/

~~~
Header:
13C1.) Compile the GDAL library, http://www.gdal.org/
 Wiki link:
1213c1-compile-the-gdal-library-httpwwwgdalorg
 Chrome link:
1213c1-compile-the-gdal-library-httpwwwgdalorg
 ~~~

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx
## 1314The _Markdown_ Language

~~~
Header:
14The _Markdown_ Language
 Wiki link:
1314the-_markdown_-language
 Chrome link:
1314the-_markdown_-language
 ~~~

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx
## 1415The `markdown` language in action

~~~
Header:
15The `markdown` language in action
 Wiki link:
1415the-markdown-language-in-action
 Chrome link:
1415the-markdown-language-in-action
 ~~~

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx
## 1516xxx lowercase links А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx

~~~
Header:
16xxx lowercase links А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx
 Wiki link:
user-content-1516xxx-lowercase-links-А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžёº--xxx
 Chrome link:
1516xxx-lowercase-links-А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё²³º--xxx
 ~~~

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx
## 1617xxx encoded links А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx

~~~
Header:
17xxx encoded links А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx
 Wiki link:
user-content-1617xxx-encoded-links-А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžёº--xxx
 Chrome link:
1617xxx-encoded-links-А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё²³º--xxx
 ~~~

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx
## 1718onlyalpha²³º

~~~
Header:
18onlyalpha²³º
 Wiki link:
1718onlyalphaº
 Chrome link:
1718onlyalpha²³º
 ~~~

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx
## 1819onlyalphaencoded²³º

~~~
Header:
19onlyalphaencoded²³º
 Wiki link:
1819onlyalphaencodedº
 Chrome link:
1819onlyalphaencoded²³º
 ~~~

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx

xxx


[Prev](DocHandleGpxFiles) (Handle GPX and QMS files) | [Home](Home) | [Manual](DocMain) | [Index](AxAdvIndex) | (Tracks, Waypoints & Co) [Next](DocGisItems)
- - -
 
***Table of contents***
    
* [Test of strangely formatted headers](#test-of-strangely-formatted-headers)
    * [01ASCII--header  with-several__spaces_and characters to delete: #&%  _-# end](#01ascii--header--with-several__spaces_and-characters-to-delete---_--end)
    * [01ASCII--header  with-several__spaces_and characters to delete: #&%  _-# end](#01ascii--header--with-several__spaces_and-characters-to-delete---_--end)
    * [02German umlauts in header: ÄÖÜäöüß should work](#02german-umlauts-in-header-ÄÖÜäöüß-should-work)
    * [02German umlauts in header: ÄÖÜäöüß should work](#02german-umlauts-in-header-%C3%84%C3%96%C3%9C%C3%A4%C3%B6%C3%BC%C3%9F-should-work)
    * [03Spanish characters: áÄäéíñóöúü should work too](#03spanish-characters-áÄäéíñóöúü-should-work-too)
    * [03Spanish characters: áÄäéíñóöúü should work too](#03spanish-characters-%C3%A1%C3%84%C3%A4%C3%A9%C3%AD%C3%B1%C3%B3%C3%B6%C3%BA%C3%BC-should-work-too)
    * [04Czech and Polish: Łódź-Počasí-Paměť národa](#04czech-and-polish-Łódź-počasí-paměť-národa)
    * [04Czech and Polish: Łódź-Počasí-Paměť národa](#04czech-and-polish-%C5%81%C3%B3d%C5%BA-po%C4%8Das%C3%AD-pam%C4%9B%C5%A5-n%C3%A1roda)
    * [05Загрузка файлов из Интернета](#05Загрузка-файлов-из-Интернета)
    * [05Загрузка файлов из Интернета](#05%D0%97%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D0%BA%D0%B0-%D1%84%D0%B0%D0%B9%D0%BB%D0%BE%D0%B2-%D0%B8%D0%B7-%D0%98%D0%BD%D1%82%D0%B5%D1%80%D0%BD%D0%B5%D1%82%D0%B0)
    * [06Cyrillic_text: Загрузка файлов из Интернета](#06cyrillic_text-Загрузка-файлов-из-Интернета)
    * [06Cyrillic_text: Загрузка файлов из Интернета](#06cyrillic_text-%D0%97%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D0%BA%D0%B0-%D1%84%D0%B0%D0%B9%D0%BB%D0%BE%D0%B2-%D0%B8%D0%B7-%D0%98%D0%BD%D1%82%D0%B5%D1%80%D0%BD%D0%B5%D1%82%D0%B0)
    * [07Armenian:  Erevan : Երևան - Երեւան](#07armenian--erevan--Երևան---Երեւան)
    * [07Armenian:  Erevan : Երևան - Երեւան](#07armenian--erevan--%D4%B5%D6%80%D6%87%D5%A1%D5%B6---%D4%B5%D6%80%D5%A5%D6%82%D5%A1%D5%B6)
    * [08²³º](#08²³º)
    * [08²³º](#08%C2%B2%C2%B3%C2%BA)
    * [090-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё](#090-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё)
    * [090-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё](#090-9a-z%D0%B0-%D1%8F%C3%9F%C3%A0%C3%A1%C3%A2%C3%A4%C3%A7%C3%A8%C3%A9%C3%AA%C3%AB%C3%AC%C3%AD%C3%AE%C3%AF%C3%B1%C3%B2%C3%B3%C3%B4%C3%B6%C3%B9%C3%BA%C3%BB%C3%BC%C3%BD%C4%85%C4%87%C4%8D%C4%8F%C4%99%C4%9B%C5%82%C5%84%C5%88%C5%93%C5%95%C5%99%C5%9B%C5%A1%C5%A5%C5%AF%C5%BA%C5%BC%C5%BE%D1%91)
    * [10А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ](#10А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ)
    * [10А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ](#10%D0%90-%D0%AF%C3%80%C3%81%C3%84%C3%87%C3%88%C3%89%C3%8A%C3%8D%C3%91%C3%93%C3%96%C3%9A%C3%9C%C3%9D%C4%84%C4%86%C4%8C%C4%8E%C4%98%C4%9A%C5%81%C5%83%C5%87%C5%98%C5%9A%C5%A0%C5%A4%C5%AE%C5%B9%C5%BB%C5%BD)
    * [11xxx  А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx](#11xxx--А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё²³º--xxx)
    * [11xxx  А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx](#11xxx--%D0%90-%D0%AF%C3%80%C3%81%C3%84%C3%87%C3%88%C3%89%C3%8A%C3%8D%C3%91%C3%93%C3%96%C3%9A%C3%9C%C3%9D%C4%84%C4%86%C4%8C%C4%8E%C4%98%C4%9A%C5%81%C5%83%C5%87%C5%98%C5%9A%C5%A0%C5%A4%C5%AE%C5%B9%C5%BB%C5%BD__0-9a-z%D0%B0-%D1%8F%C3%9F%C3%A0%C3%A1%C3%A2%C3%A4%C3%A7%C3%A8%C3%A9%C3%AA%C3%AB%C3%AC%C3%AD%C3%AE%C3%AF%C3%B1%C3%B2%C3%B3%C3%B4%C3%B6%C3%B9%C3%BA%C3%BB%C3%BC%C3%BD%C4%85%C4%87%C4%8D%C4%8F%C4%99%C4%9B%C5%82%C5%84%C5%88%C5%93%C5%95%C5%99%C5%9B%C5%A1%C5%A5%C5%AF%C5%BA%C5%BC%C5%BE%D1%91%C2%B2%C2%B3%C2%BA--xxx)
    * [12![EditDetails](images/DocGisItemsWpt/EditDetails.png) View / Edit Details](#12editdetails-view--edit-details)
    * [12![EditDetails](images/DocGisItemsWpt/EditDetails.png) View / Edit Details](#12editdetails-view--edit-details)
    * [13C1.) Compile the GDAL library, http://www.gdal.org/](#13c1-compile-the-gdal-library-httpwwwgdalorg)
    * [13C1.) Compile the GDAL library, http://www.gdal.org/](#13c1-compile-the-gdal-library-httpwwwgdalorg)
    * [14The _Markdown_ Language](#14the-markdown-language)
    * [14The _Markdown_ Language](#14the-markdown-language)
    * [15The `markdown` language in action](#15the-markdown-language-in-action)
    * [15The `markdown` language in action](#15the-markdown-language-in-action)
    * [16xxx lowercase links А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx](#16xxx-lowercase-links-а-яàáäçèéêíñóöúüýąćčďęěłńňřśšťůźżž__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё²³º--xxx)
    * [16xxx lowercase links А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx](#16xxx-lowercase-links-%D0%B0-%D1%8F%C3%A0%C3%A1%C3%A4%C3%A7%C3%A8%C3%A9%C3%AA%C3%AD%C3%B1%C3%B3%C3%B6%C3%BA%C3%BC%C3%BD%C4%85%C4%87%C4%8D%C4%8F%C4%99%C4%9B%C5%82%C5%84%C5%88%C5%99%C5%9B%C5%A1%C5%A5%C5%AF%C5%BA%C5%BC%C5%BE__0-9a-z%D0%B0-%D1%8F%C3%9F%C3%A0%C3%A1%C3%A2%C3%A4%C3%A7%C3%A8%C3%A9%C3%AA%C3%AB%C3%AC%C3%AD%C3%AE%C3%AF%C3%B1%C3%B2%C3%B3%C3%B4%C3%B6%C3%B9%C3%BA%C3%BB%C3%BC%C3%BD%C4%85%C4%87%C4%8D%C4%8F%C4%99%C4%9B%C5%82%C5%84%C5%88%C5%93%C5%95%C5%99%C5%9B%C5%A1%C5%A5%C5%AF%C5%BA%C5%BC%C5%BE%D1%91%C2%B2%C2%B3%C2%BA--xxx)
    * [17xxx encoded links А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx](#17xxx-encoded-links-%D0%90-%D0%AF%C3%80%C3%81%C3%84%C3%87%C3%88%C3%89%C3%8A%C3%8D%C3%91%C3%93%C3%96%C3%9A%C3%9C%C3%9D%C4%84%C4%86%C4%8C%C4%8E%C4%98%C4%9A%C5%81%C5%83%C5%87%C5%98%C5%9A%C5%A0%C5%A4%C5%AE%C5%B9%C5%BB%C5%BD__0-9a-z%D0%B0-%D1%8F%C3%9F%C3%A0%C3%A1%C3%A2%C3%A4%C3%A7%C3%A8%C3%A9%C3%AA%C3%AB%C3%AC%C3%AD%C3%AE%C3%AF%C3%B1%C3%B2%C3%B3%C3%B4%C3%B6%C3%B9%C3%BA%C3%BB%C3%BC%C3%BD%C4%85%C4%87%C4%8D%C4%8F%C4%99%C4%9B%C5%82%C5%84%C5%88%C5%93%C5%95%C5%99%C5%9B%C5%A1%C5%A5%C5%AF%C5%BA%C5%BC%C5%BE%D1%91%C2%B2%C2%B3%C2%BA--xxx)
    * [18²³º](#18º)
    * [18²³º](#18%C2%BA)
    * [19²³º](#19%C2%BA)
    * [19²³º](#19%25C2%25BA)


* * * * * * * * * *
 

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
## 01ASCII--header  with-several__spaces_and characters to delete: #&%  _-# end

~~~
Header:
01ASCII--header  with-several__spaces_and characters to delete: #&%  _-# end
Link:
01ascii--header--with-several__spaces_and-characters-to-delete---_--end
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
## 02German umlauts in header: ÄÖÜäöüß should work

~~~
Header:
02German umlauts in header: ÄÖÜäöüß should work
Link:
02german-umlauts-in-header-ÄÖÜäöüß-should-work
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
## 03Spanish characters: áÄäéíñóöúü should work too

~~~
Header:
03Spanish characters: áÄäéíñóöúü should work too
Link:
03spanish-characters-áÄäéíñóöúü-should-work-too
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
## 04Czech and Polish: Łódź-Počasí-Paměť národa

~~~
Header:
04Czech and Polish: Łódź-Počasí-Paměť národa
Link:
04czech-and-polish-Łódź-počasí-paměť-národa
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
## 05Загрузка файлов из Интернета

~~~
Header:
05Загрузка файлов из Интернета
Link:
05Загрузка-файлов-из-Интернета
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
## 06Cyrillic_text: Загрузка файлов из Интернета

~~~
Header:
06Cyrillic_text: Загрузка файлов из Интернета
Link:
06cyrillic_text-Загрузка-файлов-из-Интернета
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
## 07Armenian:  Erevan : Երևան - Երեւան

~~~
Header:
07Armenian:  Erevan : Երևան - Երեւան
Link:
07armenian--erevan--Երևան---Երեւան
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
## 08²³º

~~~
Header:
08²³º
Link:
08²³º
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
## 090-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё

~~~
Header:
090-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё
Link:
090-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё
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
## 10А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ

~~~
Header:
10А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ
Link:
10А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ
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
## 11xxx  А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx

~~~
Header:
11xxx  А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx
Link:
11xxx--А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё²³º--xxx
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
## 12![EditDetails](images/DocGisItemsWpt/EditDetails.png) View / Edit Details

~~~
Header:
12![EditDetails](images/DocGisItemsWpt/EditDetails.png) View / Edit Details
Link:
12editdetails-view--edit-details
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
## 13C1.) Compile the GDAL library, http://www.gdal.org/

~~~
Header:
13C1.) Compile the GDAL library, http://www.gdal.org/
Link:
13c1-compile-the-gdal-library-httpwwwgdalorg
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
## 14The _Markdown_ Language

~~~
Header:
14The _Markdown_ Language
Link:
14the-markdown-language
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
## 15The `markdown` language in action

~~~
Header:
15The `markdown` language in action
Link:
15the-markdown-language-in-action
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
## 16xxx lowercase links А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx

~~~
Header:
16xxx lowercase links А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx
Link:
16xxx-lowercase-links-а-яàáäçèéêíñóöúüýąćčďęěłńňřśšťůźżž__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё²³º--xxx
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
## 17xxx encoded links А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx

~~~
Header:
17xxx encoded links А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx
Link:
17xxx-encoded-links-%D0%90-%D0%AF%C3%80%C3%81%C3%84%C3%87%C3%88%C3%89%C3%8A%C3%8D%C3%91%C3%93%C3%96%C3%9A%C3%9C%C3%9D%C4%84%C4%86%C4%8C%C4%8E%C4%98%C4%9A%C5%81%C5%83%C5%87%C5%98%C5%9A%C5%A0%C5%A4%C5%AE%C5%B9%C5%BB%C5%BD__0-9a-z%D0%B0-%D1%8F%C3%9F%C3%A0%C3%A1%C3%A2%C3%A4%C3%A7%C3%A8%C3%A9%C3%AA%C3%AB%C3%AC%C3%AD%C3%AE%C3%AF%C3%B1%C3%B2%C3%B3%C3%B4%C3%B6%C3%B9%C3%BA%C3%BB%C3%BC%C3%BD%C4%85%C4%87%C4%8D%C4%8F%C4%99%C4%9B%C5%82%C5%84%C5%88%C5%93%C5%95%C5%99%C5%9B%C5%A1%C5%A5%C5%AF%C5%BA%C5%BC%C5%BE%D1%91%C2%B2%C2%B3%C2%BA--xxx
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
## 18²³º

~~~
Header:
18²³º
Link:
18º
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
## 19²³º

~~~
Header:
19²³º
Link:
19%C2%BA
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

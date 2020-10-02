
[Prev](DocHandleGpxFiles) (Handle GPX and QMS files) | [Home](Home) | [Manual](DocMain) | [Index](AxAdvIndex) | (Tracks, Waypoints & Co) [Next](DocGisItems)
- - -
 
***Table of contents***
    
* [Test of strangely formatted headers](#test-of-strangely-formatted-headers)
    * [Wiki:   01: ASCII--header  with-several__spaces_and characters to delete: #&%  _-# end](#01-ascii--header--with-several__spaces_and-characters-to-delete---_--end)
    * [Chrome: 01: ASCII--header  with-several__spaces_and characters to delete: #&%  _-# end](#01-ascii--header--with-several__spaces_and-characters-to-delete---_--end)
    * [Wiki:   02: German umlauts in header: ÄÖÜäöüß](#user-content-02-german-umlauts-in-header-ÄÖÜäöüß)
    * [Chrome: 02: German umlauts in header: ÄÖÜäöüß](#02-german-umlauts-in-header-ÄÖÜäöüß)
    * [Wiki:   03: Spanish characters: áÄäéíñóöúü](#user-content-03-spanish-characters-áÄäéíñóöúü)
    * [Chrome: 03: Spanish characters: áÄäéíñóöúü](#03-spanish-characters-áÄäéíñóöúü)
    * [Wiki:   04: Czech and Polish: Łódź-Počasí-Paměť národa](#user-content-04-czech-and-polish-Łódź-počasí-paměť-národa)
    * [Chrome: 04: Czech and Polish: Łódź-Počasí-Paměť národa](#04-czech-and-polish-Łódź-počasí-paměť-národa)
    * [Wiki:   05: Загрузка файлов из Интернета](#user-content-05-Загрузка-файлов-из-Интернета)
    * [Chrome: 05: Загрузка файлов из Интернета](#05-Загрузка-файлов-из-Интернета)
    * [Wiki:   06: Cyrillic_text: Загрузка файлов из Интернета](#user-content-06-cyrillic_text-Загрузка-файлов-из-Интернета)
    * [Chrome: 06: Cyrillic_text: Загрузка файлов из Интернета](#06-cyrillic_text-Загрузка-файлов-из-Интернета)
    * [Wiki:   07: Armenian upper and lower:  Erevan : Երևան - Երեւան](#user-content-07-armenian-upper-and-lower--erevan--Երևան---Երեւան)
    * [Chrome: 07: Armenian upper and lower:  Erevan : Երևան - Երեւան](#07-armenian-upper-and-lower--erevan--Երևան---Երեւան)
    * [Wiki:   08: ²³º](#08-º)
    * [Chrome: 08: ²³º](#08-²³º)
    * [Wiki:   09: 0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё](#09-0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё)
    * [Chrome: 09: 0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё](#09-0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё)
    * [Wiki:   10: А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ](#user-content-10-А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ)
    * [Chrome: 10: А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ](#10-А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ)
    * [Wiki:   11: xxx  А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx](#user-content-11-xxx--А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžёº--xxx)
    * [Chrome: 11: xxx  А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx](#11-xxx--А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё²³º--xxx)
    * [Wiki:   12: ![EditDetails](images/DocGisItemsWpt/EditDetails.png) View / Edit Details](#12--view--edit-details)
    * [Chrome: 12: ![EditDetails](images/DocGisItemsWpt/EditDetails.png) View / Edit Details](#12-editdetails-view--edit-details)
    * [Wiki:   13: C1.) Compile the GDAL library, http://www.gdal.org/](#13-c1-compile-the-gdal-library-httpwwwgdalorg)
    * [Chrome: 13: C1.) Compile the GDAL library, http://www.gdal.org/](#13-c1-compile-the-gdal-library-httpwwwgdalorg)
    * [Wiki:   14: The _Markdown Language_](#14-the-markdown-language)
    * [Chrome: 14: The _Markdown Language_](#14-the-markdown-language)
    * [Wiki:   15: The `markdown` language in action](#15-the-markdown-language-in-action)
    * [Chrome: 15: The `markdown` language in action](#15-the-markdown-language-in-action)
    * [Wiki:   16: xxx lowercase links А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx](#user-content-16-xxx-lowercase-links-А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžёº--xxx)
    * [Chrome: 16: xxx lowercase links А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx](#16-xxx-lowercase-links-А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё²³º--xxx)
    * [Wiki:   17: xxx encoded links А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx](#user-content-17-xxx-encoded-links-А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžёº--xxx)
    * [Chrome: 17: xxx encoded links А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx](#17-xxx-encoded-links-А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё²³º--xxx)
    * [Wiki:   18: onlyalpha:{KNOWNOTHERS}](#18-onlyalphaknownothers)
    * [Chrome: 18: onlyalpha:{KNOWNOTHERS}](#18-onlyalphaknownothers)
    * [Wiki:   19: Créer une trace (route) à l'aide de waypoints](#19-créer-une-trace-route-à-laide-de-waypoints)
    * [Chrome: 19: Créer une trace (route) à l'aide de waypoints](#19-créer-une-trace-route-à-laide-de-waypoints)
    * [Wiki:   20: Étapes après le premier démarrage](#user-content-20-Étapes-après-le-premier-démarrage)
    * [Chrome: 20: Étapes après le premier démarrage](#20-Étapes-après-le-premier-démarrage)
    * [Wiki:   21: x)¡.%|¿(¨?»'*​[>/«=©→<! ,+`:;\@]&"x](#21-x-x)
    * [Chrome: 21: x)¡.%|¿(¨?»'*​[>/«=©→<! ,+`:;\@]&"x](#21-x-x)
    * [Wiki:   22: xxx¡¿¨»«©→xxx](#22-xxxxxx)
    * [Chrome: 22: xxx¡¿¨»«©→xxx](#22-xxxxxx)
    * [Wiki:   23-xxx)#¡.%|¿(¨?»'*​[>/«=©→<! ,+`:;\@]&"°-xxx](#23-xxx--xxx)
    * [Chrome: 23-xxx)#¡.%|¿(¨?»'*​[>/«=©→<! ,+`:;\@]&"°-xxx](#23-xxx--xxx)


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


## 01: ASCII--header  with-several__spaces_and characters to delete: #&%  _-# end

~~~
Header:
01: ASCII--header  with-several__spaces_and characters to delete: #&%  _-# end
 Wiki link:
01-ascii--header--with-several__spaces_and-characters-to-delete---_--end
 Chrome link:
01-ascii--header--with-several__spaces_and-characters-to-delete---_--end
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


## 02: German umlauts in header: ÄÖÜäöüß

~~~
Header:
02: German umlauts in header: ÄÖÜäöüß
 Wiki link:
user-content-02-german-umlauts-in-header-ÄÖÜäöüß
 Chrome link:
02-german-umlauts-in-header-ÄÖÜäöüß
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


## 03: Spanish characters: áÄäéíñóöúü

~~~
Header:
03: Spanish characters: áÄäéíñóöúü
 Wiki link:
user-content-03-spanish-characters-áÄäéíñóöúü
 Chrome link:
03-spanish-characters-áÄäéíñóöúü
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


## 04: Czech and Polish: Łódź-Počasí-Paměť národa

~~~
Header:
04: Czech and Polish: Łódź-Počasí-Paměť národa
 Wiki link:
user-content-04-czech-and-polish-Łódź-počasí-paměť-národa
 Chrome link:
04-czech-and-polish-Łódź-počasí-paměť-národa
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


## 05: Загрузка файлов из Интернета

~~~
Header:
05: Загрузка файлов из Интернета
 Wiki link:
user-content-05-Загрузка-файлов-из-Интернета
 Chrome link:
05-Загрузка-файлов-из-Интернета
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


## 06: Cyrillic_text: Загрузка файлов из Интернета

~~~
Header:
06: Cyrillic_text: Загрузка файлов из Интернета
 Wiki link:
user-content-06-cyrillic_text-Загрузка-файлов-из-Интернета
 Chrome link:
06-cyrillic_text-Загрузка-файлов-из-Интернета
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


## 07: Armenian upper and lower:  Erevan : Երևան - Երեւան

~~~
Header:
07: Armenian upper and lower:  Erevan : Երևան - Երեւան
 Wiki link:
user-content-07-armenian-upper-and-lower--erevan--Երևան---Երեւան
 Chrome link:
07-armenian-upper-and-lower--erevan--Երևան---Երեւան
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


## 08: ²³º

~~~
Header:
08: ²³º
 Wiki link:
08-º
 Chrome link:
08-²³º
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


## 09: 0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё

~~~
Header:
09: 0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё
 Wiki link:
09-0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё
 Chrome link:
09-0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё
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


## 10: А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ

~~~
Header:
10: А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ
 Wiki link:
user-content-10-А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ
 Chrome link:
10-А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ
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


## 11: xxx  А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx

~~~
Header:
11: xxx  А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx
 Wiki link:
user-content-11-xxx--А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžёº--xxx
 Chrome link:
11-xxx--А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё²³º--xxx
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


## 12: ![EditDetails](images/DocGisItemsWpt/EditDetails.png) View / Edit Details

~~~
Header:
12: ![EditDetails](images/DocGisItemsWpt/EditDetails.png) View / Edit Details
 Wiki link:
12--view--edit-details
 Chrome link:
12-editdetails-view--edit-details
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


## 13: C1.) Compile the GDAL library, http://www.gdal.org/

~~~
Header:
13: C1.) Compile the GDAL library, http://www.gdal.org/
 Wiki link:
13-c1-compile-the-gdal-library-httpwwwgdalorg
 Chrome link:
13-c1-compile-the-gdal-library-httpwwwgdalorg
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


## 14: The _Markdown Language_

~~~
Header:
14: The _Markdown Language_
 Wiki link:
14-the-markdown-language
 Chrome link:
14-the-markdown-language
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


## 15: The `markdown` language in action

~~~
Header:
15: The `markdown` language in action
 Wiki link:
15-the-markdown-language-in-action
 Chrome link:
15-the-markdown-language-in-action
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


## 16: xxx lowercase links А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx

~~~
Header:
16: xxx lowercase links А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx
 Wiki link:
user-content-16-xxx-lowercase-links-А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžёº--xxx
 Chrome link:
16-xxx-lowercase-links-А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё²³º--xxx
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


## 17: xxx encoded links А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx

~~~
Header:
17: xxx encoded links А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё&²³º--xxx
 Wiki link:
user-content-17-xxx-encoded-links-А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžёº--xxx
 Chrome link:
17-xxx-encoded-links-А-ЯÀÁÄÇÈÉÊÍÑÓÖÚÜÝĄĆČĎĘĚŁŃŇŘŚŠŤŮŹŻŽ__0-9a-zа-яßàáâäçèéêëìíîïñòóôöùúûüýąćčďęěłńňœŕřśšťůźżžё²³º--xxx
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


## 18: onlyalpha:{KNOWNOTHERS}

~~~
Header:
18: onlyalpha:{KNOWNOTHERS}
 Wiki link:
18-onlyalphaknownothers
 Chrome link:
18-onlyalphaknownothers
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


## 19: Créer une trace (route) à l'aide de waypoints

~~~
Header:
19: Créer une trace (route) à l'aide de waypoints
 Wiki link:
19-créer-une-trace-route-à-laide-de-waypoints
 Chrome link:
19-créer-une-trace-route-à-laide-de-waypoints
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


## 20: Étapes après le premier démarrage

~~~
Header:
20: Étapes après le premier démarrage
 Wiki link:
user-content-20-Étapes-après-le-premier-démarrage
 Chrome link:
20-Étapes-après-le-premier-démarrage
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


## 21: x)¡.%|¿(¨?»'*​[>/«=©→<! ,+`:;\@]&"x

~~~
Header:
21: x)¡.%|¿(¨?»'*​[>/«=©→<! ,+`:;\@]&"x
 Wiki link:
21-x-x
 Chrome link:
21-x-x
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


## 22: xxx¡¿¨»«©→xxx

~~~
Header:
22: xxx¡¿¨»«©→xxx
 Wiki link:
22-xxxxxx
 Chrome link:
22-xxxxxx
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


## 23-xxx)#¡.%|¿(¨?»'*​[>/«=©→<! ,+`:;\@]&"°-xxx

~~~
Header:
23-xxx)#¡.%|¿(¨?»'*​[>/«=©→<! ,+`:;\@]&"°-xxx
 Wiki link:
23-xxx--xxx
 Chrome link:
23-xxx--xxx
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



[Prev](DocHandleGpxFiles) (Handle GPX and QMS files) | [Home](Home) | [Manual](DocMain) | [Index](AxAdvIndex) | (Tracks, Waypoints & Co) [Next](DocGisItems)
- - -
 
***Table of contents***

* [Test of strangely formatted headers](#test-of-strangely-formatted-headers)
    * [View / Edit Details](#-view--edit-details)
    * [German umlauts in header: äöüß should work](#german-umlauts-in-header-ÄÖÜäöüß-should-work)
    * [German umlauts in header: äöüß should work](#user-content-german-umlauts-in-header-ÄÖÜäöüß-should-work)    
    * [Spanish characters: áÄäéíñóöúü should work too](#user-content-spanish-characters-áÄäéíñóöúü-should-work-too)
    * [Загрузка файлов из Интернета - working](#user-content-Загрузка-файлов-из-Интернета)
    * [Загрузка файлов из Интернета - not working](#загрузка-файлов-из-интернета)
    
    * [Cyrillic text: Загрузка файлов из Интернета - working](#user-content-cyrillic-text-Загрузка-файлов-из-Интернета)
    * [Armenian - not working](#armenian--erevan--%D5%A5%D6%80%D6%87%D5%A1%D5%B6---%D5%A5%D6%80%D5%A5%D6%82%D5%A1%D5%B6)
    * [Armenian1 working](#user-content-armenian--erevan--Երևան---Երեւան)
    * [Armenian2 - not working](#armenian--erevan--Երևան---Երեւան)    
    * [View / Edit Details](#-view--edit-details)
        * [C1.) Compile the GDAL library, http://www.gdal.org/](#c1-compile-the-gdal-library-httpwwwgdalorg)
    * [The _Markdown_ Language](#the-markdown-language)
    * [The `markdown` language in action](#the-markdown-language-in-action)

* * * * * * * * * *
 

# Test of strangely formatted headers

## Header with several spaces and characters to delete: #&%  # end

## ![EditDetails](images/DocGisItemsWpt/EditDetails.png) View / Edit Details


https://github.com/Maproom/qmapshack/wiki/DocGisItemsWpt#-view--edit-details  anchor on server

file:///D:/Temp/GitWikiCopy/DocGisItemsWpt.md#editdetails-view--edit-details  local anchor 

QMS supports online search of coordinates for geographical locations or addresses using different services.



QMS supports online search of coordinates for geographical locations or addresses using different services.

Click the menu entry `Workspace - Geosearch` (toggle!) to open a search project in the workspace. This search project behaves like a normal project. Simply type your search text in the input field as you are used to from a browser search. Pressing `Return` on the keyboard will start the search operation.

Geosearch requires some initial setup. 

* To open the setup click the setup icon (the wheel in the search project). 
* Select one of the supported services from the menu:
    * OSM Nomatim
    * Geonames Places (no address search)
    * Geonames Address (address search, requires registered user name)
    * Google (use of API key optional, recommended, if search quota exceeded)
    
* If the menu entry `Accumulative results` (toggle!) is selected, then you can collect (accumulate) the results of several searches in the search project. Otherwise the search results are cleaned before new search results are displayed. The status of this toggle is shown in the search icon in front of the edit field 
( ![No accumulation](images/DocSearchGoogle/GeosearchIcon1.jpg "No accumulation") vs. ![Accumulation](images/DocSearchGoogle/GeosearchIcon2.jpg "Accumulation")).
* Using the menu entry `Reset results` you can clean the list of search results.
* Some of the services need additional setup information. To supply this information click the menu entry `Configure services` and insert the requested information into the edit fields. This setup window provides also links to the usage and license conditions of the services. The setup information is saved in the QMS configuration for further use.
    
## German umlauts in header: ÄÖÜäöüß should work


~~~
<a id="user-content-german-umlauts-in-heasder-äöüß-should-work" class="anchor" href="#german-umlauts-in-heasder-%C3%A4%C3%B6%C3%BC%C3%9F-should-work" aria-hidden="true">
~~~

QMS supports online search of coordinates for geographical locations or addresses using different services.

Click the menu entry `Workspace - Geosearch` (toggle!) to open a search project in the workspace. This search project behaves like a normal project. Simply type your search text in the input field as you are used to from a browser search. Pressing `Return` on the keyboard will start the search operation.

Geosearch requires some initial setup. 

* To open the setup click the setup icon (the wheel in the search project). 
* Select one of the supported services from the menu:
    * OSM Nomatim
    * Geonames Places (no address search)
    * Geonames Address (address search, requires registered user name)
    * Google (use of API key optional, recommended, if search quota exceeded)
    
* If the menu entry `Accumulative results` (toggle!) is selected, then you can collect (accumulate) the results of several searches in the search project. Otherwise the search results are cleaned before new search results are displayed. The status of this toggle is shown in the search icon in front of the edit field 
( ![No accumulation](images/DocSearchGoogle/GeosearchIcon1.jpg "No accumulation") vs. ![Accumulation](images/DocSearchGoogle/GeosearchIcon2.jpg "Accumulation")).
* Using the menu entry `Reset results` you can clean the list of search results.
* Some of the services need additional setup information. To supply this information click the menu entry `Configure services` and insert the requested information into the edit fields. This setup window provides also links to the usage and license conditions of the services. The setup information is saved in the QMS configuration for further use.
    
## Spanish characters: áÄäéíñóöúü should work too

QMS supports online search of coordinates for geographical locations or addresses using different services.

Click the menu entry `Workspace - Geosearch` (toggle!) to open a search project in the workspace. This search project behaves like a normal project. Simply type your search text in the input field as you are used to from a browser search. Pressing `Return` on the keyboard will start the search operation.

Geosearch requires some initial setup. 

* To open the setup click the setup icon (the wheel in the search project). 
* Select one of the supported services from the menu:
    * OSM Nomatim
    * Geonames Places (no address search)
    * Geonames Address (address search, requires registered user name)
    * Google (use of API key optional, recommended, if search quota exceeded)
    
* If the menu entry `Accumulative results` (toggle!) is selected, then you can collect (accumulate) the results of several searches in the search project. Otherwise the search results are cleaned before new search results are displayed. The status of this toggle is shown in the search icon in front of the edit field 
( ![No accumulation](images/DocSearchGoogle/GeosearchIcon1.jpg "No accumulation") vs. ![Accumulation](images/DocSearchGoogle/GeosearchIcon2.jpg "Accumulation")).
* Using the menu entry `Reset results` you can clean the list of search results.
* Some of the services need additional setup information. To supply this information click the menu entry `Configure services` and insert the requested information into the edit fields. This setup window provides also links to the usage and license conditions of the services. The setup information is saved in the QMS configuration for further use.

## Czech and Polish: Łódź-Počasí-Paměť národa

## Загрузка файлов из Интернета    


~~~
<a id="user-content-Загрузка-файлов-из-Интернета" class="anchor" href="#%D0%97%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D0%BA%D0%B0-%D1%84%D0%B0%D0%B9%D0%BB%D0%BE%D0%B2-%D0%B8%D0%B7-%D0%98%D0%BD%D1%82%D0%B5%D1%80%D0%BD%D0%B5%D1%82%D0%B0" aria-hidden="true"></a>Загрузка файлов из Интернета
~~~

## Cyrillic_text: Загрузка файлов из Интернета

QMS supports online search of coordinates for geographical locations or addresses using different services.

Click the menu entry `Workspace - Geosearch` (toggle!) to open a search project in the workspace. This search project behaves like a normal project. Simply type your search text in the input field as you are used to from a browser search. Pressing `Return` on the keyboard will start the search operation.

Geosearch requires some initial setup. 

* To open the setup click the setup icon (the wheel in the search project). 
* Select one of the supported services from the menu:
    * OSM Nomatim
    * Geonames Places (no address search)
    * Geonames Address (address search, requires registered user name)
    * Google (use of API key optional, recommended, if search quota exceeded)
    
* If the menu entry `Accumulative results` (toggle!) is selected, then you can collect (accumulate) the results of several searches in the search project. Otherwise the search results are cleaned before new search results are displayed. The status of this toggle is shown in the search icon in front of the edit field 
( ![No accumulation](images/DocSearchGoogle/GeosearchIcon1.jpg "No accumulation") vs. ![Accumulation](images/DocSearchGoogle/GeosearchIcon2.jpg "Accumulation")).
* Using the menu entry `Reset results` you can clean the list of search results.
* Some of the services need additional setup information. To supply this information click the menu entry `Configure services` and insert the requested information into the edit fields. This setup window provides also links to the usage and license conditions of the services. The setup information is saved in the QMS configuration for further use.

## Armenian:  Erevan : Երևան - Երեւան

~~~
<a id="user-content-armenian--erevan--Երևան---Երեւան" class="anchor" href="#armenian--erevan--%D4%B5%D6%80%D6%87%D5%A1%D5%B6---%D4%B5%D6%80%D5%A5%D6%82%D5%A1%D5%B6" aria-hidden="true"></a>Armenian:  Erevan : Երևան - Երեւան
~~~

## ![EditDetails](images/DocGisItemsWpt/EditDetails.png) View / Edit Details


https://github.com/Maproom/qmapshack/wiki/DocGisItemsWpt#-view--edit-details  anchor on server

file:///D:/Temp/GitWikiCopy/DocGisItemsWpt.md#editdetails-view--edit-details  local anchor 

QMS supports online search of coordinates for geographical locations or addresses using different services.

Click the menu entry `Workspace - Geosearch` (toggle!) to open a search project in the workspace. This search project behaves like a normal project. Simply type your search text in the input field as you are used to from a browser search. Pressing `Return` on the keyboard will start the search operation.

Geosearch requires some initial setup. 

* To open the setup click the setup icon (the wheel in the search project). 
* Select one of the supported services from the menu:
    * OSM Nomatim
    * Geonames Places (no address search)
    * Geonames Address (address search, requires registered user name)
    * Google (use of API key optional, recommended, if search quota exceeded)
    
* If the menu entry `Accumulative results` (toggle!) is selected, then you can collect (accumulate) the results of several searches in the search project. Otherwise the search results are cleaned before new search results are displayed. The status of this toggle is shown in the search icon in front of the edit field 
( ![No accumulation](images/DocSearchGoogle/GeosearchIcon1.jpg "No accumulation") vs. ![Accumulation](images/DocSearchGoogle/GeosearchIcon2.jpg "Accumulation")).
* Using the menu entry `Reset results` you can clean the list of search results.
* Some of the services need additional setup information. To supply this information click the menu entry `Configure services` and insert the requested information into the edit fields. This setup window provides also links to the usage and license conditions of the services. The setup information is saved in the QMS configuration for further use.

### C1.) Compile the GDAL library, http://www.gdal.org/

QMS supports online search of coordinates for geographical locations or addresses using different services.

Click the menu entry `Workspace - Geosearch` (toggle!) to open a search project in the workspace. This search project behaves like a normal project. Simply type your search text in the input field as you are used to from a browser search. Pressing `Return` on the keyboard will start the search operation.

Geosearch requires some initial setup. 

* To open the setup click the setup icon (the wheel in the search project). 
* Select one of the supported services from the menu:
    * OSM Nomatim
    * Geonames Places (no address search)
    * Geonames Address (address search, requires registered user name)
    * Google (use of API key optional, recommended, if search quota exceeded)
    
* If the menu entry `Accumulative results` (toggle!) is selected, then you can collect (accumulate) the results of several searches in the search project. Otherwise the search results are cleaned before new search results are displayed. The status of this toggle is shown in the search icon in front of the edit field 
( ![No accumulation](images/DocSearchGoogle/GeosearchIcon1.jpg "No accumulation") vs. ![Accumulation](images/DocSearchGoogle/GeosearchIcon2.jpg "Accumulation")).
* Using the menu entry `Reset results` you can clean the list of search results.
* Some of the services need additional setup information. To supply this information click the menu entry `Configure services` and insert the requested information into the edit fields. This setup window provides also links to the usage and license conditions of the services. The setup information is saved in the QMS configuration for further use.

## The _Markdown_ Language

QMS supports online search of coordinates for geographical locations or addresses using different services.

Click the menu entry `Workspace - Geosearch` (toggle!) to open a search project in the workspace. This search project behaves like a normal project. Simply type your search text in the input field as you are used to from a browser search. Pressing `Return` on the keyboard will start the search operation.

Geosearch requires some initial setup. 

* To open the setup click the setup icon (the wheel in the search project). 
* Select one of the supported services from the menu:
    * OSM Nomatim
    * Geonames Places (no address search)
    * Geonames Address (address search, requires registered user name)
    * Google (use of API key optional, recommended, if search quota exceeded)
    
* If the menu entry `Accumulative results` (toggle!) is selected, then you can collect (accumulate) the results of several searches in the search project. Otherwise the search results are cleaned before new search results are displayed. The status of this toggle is shown in the search icon in front of the edit field 
( ![No accumulation](images/DocSearchGoogle/GeosearchIcon1.jpg "No accumulation") vs. ![Accumulation](images/DocSearchGoogle/GeosearchIcon2.jpg "Accumulation")).
* Using the menu entry `Reset results` you can clean the list of search results.
* Some of the services need additional setup information. To supply this information click the menu entry `Configure services` and insert the requested information into the edit fields. This setup window provides also links to the usage and license conditions of the services. The setup information is saved in the QMS configuration for further use.


## The `markdown` language in action

QMS supports online search of coordinates for geographical locations or addresses using different services.

Click the menu entry `Workspace - Geosearch` (toggle!) to open a search project in the workspace. This search project behaves like a normal project. Simply type your search text in the input field as you are used to from a browser search. Pressing `Return` on the keyboard will start the search operation.

Geosearch requires some initial setup. 

* To open the setup click the setup icon (the wheel in the search project). 
* Select one of the supported services from the menu:
    * OSM Nomatim
    * Geonames Places (no address search)
    * Geonames Address (address search, requires registered user name)
    * Google (use of API key optional, recommended, if search quota exceeded)
    
* If the menu entry `Accumulative results` (toggle!) is selected, then you can collect (accumulate) the results of several searches in the search project. Otherwise the search results are cleaned before new search results are displayed. The status of this toggle is shown in the search icon in front of the edit field 
( ![No accumulation](images/DocSearchGoogle/GeosearchIcon1.jpg "No accumulation") vs. ![Accumulation](images/DocSearchGoogle/GeosearchIcon2.jpg "Accumulation")).
* Using the menu entry `Reset results` you can clean the list of search results.
* Some of the services need additional setup information. To supply this information click the menu entry `Configure services` and insert the requested information into the edit fields. This setup window provides also links to the usage and license conditions of the services. The setup information is saved in the QMS configuration for further use.

Compare Markdown versions:


https://johnmacfarlane.net/babelmark2/faq.html#what-are-some-examples-of-interesting-divergences-between-implementations

# Examples of misformmatted Markdown

## HTML patterns in MD

### HTML character entities

xxx &Downarrow; xxx &EmptySmallSquare; xxx

### HTML decimal pattern

xxx &#123; xxx &#456; xxx

### HTML hexadecimal pattern

xxx &#x0123; xxx &#x0456; xxx &#x2203;

## Wrong headers

###Header text with missing space

Header with underlining
=  

Another one with
second line and spaces at start of line
  --
  
No setext heading but horizontal line
    
---

## heading	with tab
    
## Leading and trailing spaces with emphasis

Emphasis with spaces: * too many spaces * find it all: *auch das *, _auch das muss kommen  _!
    
## Missing space in lists

  *abcd
   1.abcd
   
  *highlighted only*
  
  * list *with highlighting* and `inline code`
  
  *wrong list *with highlighting*
  
  +abcd
  
  -abcd
  
## Code vs. strikethrough   

A code fence is a sequence of at least three consecutive backtick characters (`) or tildes (~). 
(Tildes and backticks cannot be mixed.) A fenced code block begins with a code fence, 
indented no more than three spaces.

Fenced Code Blocks are only supported at the document root level. Therefore, they cannot be nested inside lists or blockquotes. If you need to nest fenced code blocks, you may want to try the third party extension SuperFences instead. 
    
1. **Check, if the Routino routing engine is correctly installed:**
    * Start QMapShack from a console window with parameter `-f` to write a debug logfile:
    
        ~~~
        path_to_qms/qmapshack.exe -f - fails in HTML
        ~~~

~~~
        code
~~~

     * open
* Code tests: `inline code with missing trailing space`missing space

    ~~~
    code - fails in HTML
    ~~~

  ~~~
  code - fails in HTML
  ~~~

     ```
     backticks
     ```

~~~
other code - ok in HTML
~~~
    
    
    
```javascript
function fancyAlert(arg) {
  if(arg) {
    $.facebox({div:'#foo'})
  }
}
```

```cmake

###############################################################################################
# CMake compatibility requirements
###############################################################################################
cmake_minimum_required(VERSION 3.0.0)

# Needed to properly handle extract translations strings when using the Ninja
# generator.
if (COMMAND CMAKE_POLICY)
    if (POLICY CMP0058)
        cmake_policy(SET CMP0058 NEW)
    endif()
endif()

if (COMMAND CMAKE_POLICY)
    if (POLICY CMP0048)
        cmake_policy(SET CMP0048 NEW)
    endif()
endif()

###############################################################################################
# Do distribution dependent stuff
###############################################################################################
string(TIMESTAMP YEAR "%Y")
set(EXPIRE_YEAR "2021")
set(DEBIAN_RELEASE_INFO "/etc/debian_version")

if(((EXISTS ${DEBIAN_RELEASE_INFO}) AND (${YEAR} LESS ${EXPIRE_YEAR})) OR APPLE)
    message( STATUS "Apply patches to fix build system on Debian")
    execute_process(COMMAND bash "-c" "patch --quiet -p1 < FindPROJ4.patch"
                    WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
                    OUTPUT_QUIET)
    execute_process(COMMAND bash "-c" "patch --quiet -p1 < FindQuaZip5.patch"
                    WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
                    OUTPUT_QUIET)
endif(((EXISTS ${DEBIAN_RELEASE_INFO}) AND (${YEAR} LESS ${EXPIRE_YEAR})) OR APPLE)

```

```mysql
create user 'django'@'172.16.1.5' identified by '1234';
grant all privileges on *.* to 'django'@'172.16.1.5' with grant option;
```  

```bat
java -jar MapsforgeSrv.jar -m \path\to\map
pause
```



~~~python
# Python code
def foo():
    if not bar:
        return True
~~~

~~~bash

# bash code
cp a b
exit
~~~       

     ~~~bash

     # bash code
     cp a b
     exit
     ~~~       

*    my list fails in HTML

     ~~~bash

     # bash code
     cp a b
     exit
     ~~~       
     
## Footnotes

Footnotes[^1] have a label[^@#$%] and the footnote's content.

[^1]: This is a footnote content.
[^@#$%]: A footnote on the label: "@#$%".

A footnote label must start with a caret ^ and may contain any inline text (including spaces) between a set of
square brackets []. Only the first caret has any special meaning.

A footnote content must start with the label followed by a colon and at least one space. The label used to define
the content must exactly match the label used in the body (including capitalization and white space).
The content would then follow the label either on the same line or on the next line. The content may
contain multiple lines, paragraphs, code blocks, blockquotes and most any other markdown syntax.
The additional lines must be indented one level (four spaces or one tab).


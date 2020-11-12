
# Test Markdown-to-HTML converter

## Test of fenced code and strike-through

~~~
fenced code
~~~

~~
strike through, 
but only with Strike extension
doesn't work in GitHub Wiki
~~

~~strike through~~


1. **Check of intended code blocks**
    * **Rule:** A code fence is a sequence of at least three consecutive backtick characters (`) or tildes (~). (Tildes and backticks cannot be mixed.) A fenced code block begins with a code fence, indented no more than three spaces.
    
        ~~~
        indented fenced code - Chrome: ok, HTML: strike-through even with low priority for extension, GitHub Wiki: ok
        without Strike extension: indented normal text
        
        ~~~
        
        ```
        also intended and otherwise fenced - everywhere fine
        ```
 
            again indented but without fences
            
            
 **Result:** 
 
 * Once strike-through doesn't work in GitHub Wiki, 
     * it can't be used in QMS Wiki Markdown,
     * Strike Markdown extension is obsolete and can be removed from code,
     * if possible, handling of intended fenced code blocks should be improved with a new Markdown extension.

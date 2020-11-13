
# Test Markdown-to-HTML converter

## Test of fenced code and strike-through

~~~
fenced code
~~~

  ~~~
  fenced intended code
  ~~~

  ```
  fenced intended code with backticks
  ```

~~
strike through, 
but only with Strike extension
doesn't work in GitHub Wiki
~~

~~strike through - ok in GitHub, behavior like emphasize: no space after delimiter!~~


1. **Check of intended code blocks**
    * **Rule:** A code fence is a sequence of at least three consecutive backtick characters (`) or tildes (~). (Tildes and backticks cannot be mixed.) A fenced code block begins with a code fence, indented no more than three spaces.
    * **Rule:** Fenced Code Blocks are only supported at the document root level. Therefore, they cannot be nested inside lists or blockquotes. If you need to nest fenced code blocks, you may want to try the third party extension SuperFences instead. 
    
        Where is the difference between handling backticks and tilde? Backticks are tached because they may start highlighting?
    
        ```
        also intended and otherwise fenced - everywhere fine
        ```
     
        ~~~
        indented fenced code - Chrome: ok, HTML: strike-through even with low priority for extension, 
        GitHub Wiki: ok
        without Strike extension: indented normal text
        ~~~
        
        ```
        also intended and otherwise fenced - everywhere fine
        ```
 
            again indented but without fences
            
            
 **Result:** 
 
 * Once strike-through doesn't work in GitHub Wiki, if delimiter is followed by a space, this is different to Chrome behavior, where the space is allowed
     * Strike Markdown extension is must be improved to create strike-through only in GitHub case,
     * if possible, handling of intended fenced code blocks should be improved with a new Markdown extension.

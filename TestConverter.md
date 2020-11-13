
# Test Markdown-to-HTML converter

## Test of fenced code and strike-through

~~~
tilde-fenced code at start of line ===> code
~~~

```
backtick-fenced code at start of line ===> code
```

  ~~~
  tilde-fenced intended code (2 spaces) ===> Chrome: code, HTML: normal text
  ~~~


  ```
  backtick-fenced intended code (2 spaces) ===> ccode
  ```

  ``
  2 backticks only ===> code
  ``
  
  `
  Single backtick ===> code
  ` 

~~
strike through, 
but only with Strike extension
doesn't work in GitHub Wiki
~~

~~strike through - ok in GitHub, behavior like emphasize: no space after delimiter!~~


1. **Check of intended code blocks**
    * **Rule:** A code fence is a sequence of at least three consecutive backtick characters (`) or tildes (~). (Tildes and backticks cannot be mixed.) A fenced code block begins with a code fence, indented no more than three spaces.
    * **Rule:** Fenced Code Blocks are only supported at the document root level. Therefore, they cannot be nested inside lists or blockquotes. If you need to nest fenced code blocks, you may want to try the third party extension SuperFences instead. 
    
      
    
        ```
        intended backtick-fenced ===> code
        ```
     
        ~~~
        indented tilde-fenced code ===> Chrome: ok, HTML: strike-through even with low priority for extension, 
        GitHub Wiki: ok
        without Strike extension: indented normal text
        ~~~
        

            indented without any fences ===> code
            
            
 **Result:** 
 
 * Once strike-through doesn't work in GitHub Wiki, if delimiter is followed by a space, this is different to Chrome behavior, where the space is allowed
     * Strike Markdown extension is must be improved to create strike-through only in GitHub case,
     * if possible, handling of intended fenced code blocks should be improved with a new Markdown extension.

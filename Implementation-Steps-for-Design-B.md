1. Check/setup codetree.
2. Run Translator Code to build codetree with code blocks (jupyter_conversion_mode = "code").
3. Execute code in codetree.
4. Run Translator to build the whole rst to notebook (jupyter_conversion_mode = "all"), for any targets of your 
   choosing (pdf, html, jupyter).
5. Combine the outputs of 4. and 2. using hashes .


**Method I**

Make 2. a separate Sphinx application with its own builder and call this application from other builders like - pdf, jupyter, html.

Advantages :- 

* flexibility of modifying, adding removing features from the code builder while using sphinx environment.

Disadvantages :- 

* Complexity 


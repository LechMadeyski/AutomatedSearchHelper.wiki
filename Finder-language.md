To search inside article one shall define a query using following commands:

* `EXACT_WORD(word,case_sensitive)` - finds an exact word in articles text, word must be put inside `""` putting parameter `case_sensitive` will find only match words with the same case (by default it can be different). Example: `EXACT_WORD("IEEE",case_sensitive)`

* `PARTIAL_WORD(word,case_sensitive)` - finds a word in article text - may be as a part of other word, word must be put inside `""`, putting parameter `case_sensitive` will find only match words with the same case (by default it can be different). Example: `PARTIAL_WORD("applica")`
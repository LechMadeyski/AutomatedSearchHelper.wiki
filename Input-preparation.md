To download articles Article Search Helper requires a list of DOIs in csv format. Such file can be created manually, but it is recommended to create it using Scopus export function.


Input file format
------------------
`.csv` shall contain following columns:
* DOI  - mandatory parameter containing DOIs of articles, if its empty for any article then it would not be processed
* Link - optional parameter  containing a link to Scopus page of article, will be used to obtain reference info and an Abstract in case of incorrect article text read

Scopus export
--------------
To get input file from Scopus one shall do the following:

1) Go to [https://www.scopus.com](https://www.scopus.com/search/form.uri?display=basic)

2) Type you search query
![ScopusSearch](images/scopus_search1.png)

3) Adjust your search and mark `All` box
![ScopusSearch](images/scopus_search2.png)

4) Click `Export` button
5) Select `.csv` format and only mark only DOI (image below)
![ScopusSearch](images/scopus_search3.png)
6) Click `Export` and save file in desired directory
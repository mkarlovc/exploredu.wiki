## Overview
ExplorEdu offers RESTful API access to integrated Open Educational data.
The api is available here: http://http://95.87.154.208:8080/api

## API index
* [Researchers search by keywords](#researchers-search-by-keywords)

## API

### Researchers search by keywords
Get researchers indexed by keywords describing their profile
#### Call
``[GET] http://http://95.87.154.208:8080/api/rsr/<keyword>``
#### Example
``http://95.87.154.208:8080/api/rsr/text%20mining``
#### Result
```
[{"scienceCode": "T", "science": "Engineering sciences and technologies", "subfield": "Intelligent systems - software", "lname": "Janez", "field": "Computer science and informatics", "mstid": "22278", "fname": "Brank", "id": "15188"}, {"scienceCode": "T", "science": "Engineering sciences and technologies", "subfield": "Intelligent systems - software", "lname": "Dunja", "field": "Computer science and informatics", "mstid": "12570", "fname": "Mladeni\u0107", "id": "7778"}]
```

### Projects search by keywords
Get projects indexed by keywords, abstract, world and domestic significance.
#### Call
``[GET] http://http://95.87.154.208:8080/api/prj/<keyword>``
#### Example
``http://95.87.154.208:8080/api/prj/text%20mining``
#### Result
```
[{"startdate": "1.8.2013", "mstid": "J2-5480", "enddate": "31.7.2016", "name": "Conquering the Curse of Dimensionality by Using Background Knowledge"}, {"startdate": "1.5.2010", "mstid": "J6-3600", "enddate": "30.4.2013", "name": "SLOVENIAN PROVERBS AS CULTURAL HERITAGE: CLASIFICATION AND CORPUS EDITING"}, {"startdate": "1.7.2011", "mstid": "L7-4119", "enddate": "30.6.2014", "name": "Co-authorship networks of slovenian scholars: Theoretical analysis and visualization user interface development"}, {"startdate": "1.5.2011", "mstid": "Z7-4083", "enddate": "31.7.2014", "name": "Language technologies for detecting the author's personal profile"}, {"startdate": "1.7.2014", "mstid": "J6-6842", "enddate": "30.6.2017", "name": "Resources, Tools and Methods for the Research of Nonstandard Internet Slovene"}, {"startdate": "1.8.2013", "mstid": "J5-5552", "enddate": "31.7.2016", "name": "Model for Domain-Specific Trend Prediction based on Semantic Enrichment of Unstructured Patterns"}]
```
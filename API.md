## Overview
ExplorEdu offers RESTful API access to integrated Open Educational data.
The api is available here:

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
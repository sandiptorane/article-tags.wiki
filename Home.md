## **Article-tag**

# **DB schema**
### *version 1*
**article-tag table**

publicationID - string (username#publication) - partition key <br>
tag           - string - sort key <br>
publication   - string - attribute <br>
username      - string - attribute <br>


**tag-count table**

publication - string - partition key <br>
tag         - string - sort key <br>
count       - int    - attribute <br>

### *version 2*
**article-tag**
PK - string (<username#<publication>) - partition key <br>
SK            - string - sort key <br>
publication   - string - attribute <br>
total_count   - number - attribute to holds total count of tag for that particular publication <br>

*GSI* -IndexName = countIndex <br>
     HASH - PK <br>
     RANGE- total_count <br>





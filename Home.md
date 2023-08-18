## **Article-tag**

# **DB schema**
**article-tag table**

publicationID - string ("<username>#<publication>") - partition key <br>
tag           - string - sort key <br>
publication   - string - attribute <br>
username      - string - attribute <br>


**tag-count table**

publication - string - partition key <br>
tag         - string - sort key <br>
count       - int    - attribute <br>


# Init repo setup



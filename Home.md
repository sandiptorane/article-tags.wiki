## **Article-tag**

# **DB schema**
**article-tag table**

publicationID - string (<username>#<publication>) - partition key
tag           - string - sort key
publication   - string - attribute
username      - string - attribute

**tag-count table**
publication - string - partition key
tag         - string - sort key
count       - int    - attribute

# Init repo setup

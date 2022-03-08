# Git and Its Features
## 1. What is Git? 

Git is the most commonly used version control system. It keeps track of the changes you make to files. Thereby, you can have a record of what has been done. You can also reach back to any specific versions that you need.

Moreover, Git also makes collaboration easier because it allows changes by multiple people to be merged into one source. So, regardless of whether you write code that only you will see, or work as part of a team, Git will be beneficial for you. 

![](https://miro.medium.com/max/1050/1*A1quE2J2v3ml7n3Zk3TCIA.png)

## 2. Why do you need Git and Github?

* Easy Collaboration — Let multiple developers work on a project where everyone can upload, edit and manage the source code. 
* Version Tracking — Helps you or your team to track and manage changes made in the source code. So you can keep a record of what you or your team members have been doing and you can also revert to any specific version if needed.
* Branching and Merging — Let’s say you need to work on a new feature for a website. You create a branch so that you won’t affect the main source code. While working on this new feature you get a request to fix an issue on a live website that too before completing this new feature. You create a new branch from the main branch and finish your work and merge this fixed branch in the main branch and continue working on your new feature branch and can easily merge this new feature branch in the main branch without worrying about the changes you make in the fix branch. But without Git and Github, it will be very difficult to maintain different copies (main copy, feature copy, and fix copy) of your source code.

# Wikidata and Its API

## 1. What is Wikidata? 

Wikidata is a free and open knowledge base that can be read and edited by both humans and machines. It acts as central storage for the structured data of its Wikimedia sister projects including Wikipedia, Wikivoyage, Wiktionary, Wikisource, and others.

Wikidata also provides support to many other sites and services beyond just Wikimedia projects.

## 2. What is an API?

API is the acronym for Application Programming Interface, which is a software intermediary which allows two different applications to communicate with each other. 

For instance, when you use a mobile app on your phone, the app connects to the Internet and sends data to a server. Then the server retrieves that data, interprets it, performs the necessary actions, and sends it back to your phone. Later on, the application interprets this data and presents you with the information you wanted in a readable way. This is what an API is because all of this happens via API.

![](https://www.cleveroad.com/images/article-previews/40ca78a7a9db7adfb6bb861fc6b8910ae2ef4bb79f5508007d166f01df5c1038.png)

## 3. What is API testing? 

API testing is a type of software testing, which analyzes an API to confirm its functionality, security, performance, and reliability as expected. These tests are executed directly on the API or as part of integration testing. 

Different types of API testing:
* Validation Testing
* Functional testing
* UI testing
* Security testing
* Load testing
* Runtime and error detection
* Penetration testing
* Fuzz testing

## 4. Wikidata API Testing

[Wikidata Query Service Page](https://www.wikidata.org/wiki/Wikidata:SPARQL_query_service/queries/examples) is a platform that provides information and examples about Wikidata's way of working. **SPARQL** (SPARQL Protocol and RDF Query Language) is a query language for databases. By using this query language, you can communicate with the database by asking questions and getting responses from the database. 

Some of the examples from tests;

* Where in the world is Antwerp:

```
#defaultView:Map
SELECT DISTINCT ?settlement ?name ?coor
WHERE
{
   ?subclass_settlement wdt:P279+ wd:Q486972 .
   ?settlement wdt:P31 ?subclass_settlement ;
               wdt:P625 ?coor ;
                rdfs:label ?name .
   FILTER regex(?name, "Antwerp", "i")
}
```

* Largest cities of the world:

```
#defaultView:BubbleChart
SELECT DISTINCT ?cityLabel ?population ?gps
WHERE
{
  ?city wdt:P31/wdt:P279* wd:Q515 .
  ?city wdt:P1082 ?population .
  ?city wdt:P625 ?gps .
  SERVICE wikibase:label {
    bd:serviceParam wikibase:language "en" .
  }
}
ORDER BY DESC(?population) LIMIT 100
```

* All Wikipedia pages: 

```
# Get all Wikipedia sites
SELECT ?item ?itemLabel ?website
WHERE 
{
  #?item wdt:P31 wd:Q10876391.
  ?item wdt:P856 ?website.
  ?website wikibase:wikiGroup "wikipedia".
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
```





# What is WikiData

Wikidata is a free and open knowledge base that can be read and edited by both humans and machines.

Wikidata acts as central storage for the structured data of its Wikimedia sister projects including Wikipedia, Wikivoyage, Wiktionary, Wikisource, and others.

# Making queries

WikiData provides interface to write queries to gather data for anything and filter freely. It kind of looks like a preparing queries.

### Here is an example:

**cats**
```
SELECT ?item ?itemLabel 

WHERE 
{


  ?item wdt:P31 wd:Q146.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }


}
```

### WikiData API

Wikidata also provides API to make SparQL queries. I use Java to make a query. Here is an example
```
SPARQLRepository sparqlRepository = new SPARQLRepository(
        "https://query.wikidata.org/");

RepositoryConnection sparqlConnection = sparqlRepository.getConnection();


String query = "SELECT ?item ?itemLabel 
WHERE 
{
  ?item wdt:P31 wd:Q146.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}";

TupleQuery tupleQuery = sparqlConnection.prepareTupleQuery(
        QueryLanguage.SPARQL, query);
System.out.println("Result for tupleQuery" + tupleQuery.evaluate());
```

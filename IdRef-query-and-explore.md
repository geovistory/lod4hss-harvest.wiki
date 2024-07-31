# Generic queries 

## URIs

### Find IdRef sameAs in Geovistory Community Project

<h4>How many</h4>

```sparql
SELECT  (COUNT(*) as ?frequency)
WHERE 
{
?s owl:sameAs ?idRef
  FILTER (CONTAINS(STR(?idRef), 'idref')) 
}
```


<h4>Group by classes</h4>

```sparql
SELECT ?class ?classLabel ?frequency
WHERE {
          {
          SELECT ?class (COUNT(*) as ?frequency)
            WHERE 
            {
             ?s owl:sameAs ?idRef;
                  a ?class.
              FILTER (CONTAINS(STR(?idRef), 'idref')) 
            }
            GROUP BY ?class ?classLabel
          }
  ?class rdfs:label ?classLabel.  
}

ORDER BY DESC(?frequency)
```



<h4>Outgoing properties</h4>

```sparql
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX ontome: <https://ontome.net/ontology/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
prefix owl: <http://www.w3.org/2002/07/owl#>


SELECT ?p (count(*) as ?frequency)
WHERE {
          {
          SELECT ?idRef
            WHERE 
            {
             ?s owl:sameAs ?idRef.
              FILTER (CONTAINS(STR(?idRef), 'idref')) 
            }
    LIMIT 100
      }
  SERVICE <https://data.idref.fr/sparql> {
  ?idRef ?p ?o} 
}
GROUP BY ?p
ORDER BY DESC(?frequency)
```





<h4>Outgoing properties of entities of authors</h4>

```sparql
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX ontome: <https://ontome.net/ontology/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
prefix owl: <http://www.w3.org/2002/07/owl#>

SELECT ?p (count(*) as ?frequency)
WHERE {
          {
          SELECT ?idRef
            WHERE 
            {
             ?s owl:sameAs ?idRef.
              FILTER (CONTAINS(STR(?idRef), 'idref')) 
            }
    LIMIT 100
      }
  SERVICE <https://data.idref.fr/sparql> {
  ?s <http://id.loc.gov/vocabulary/relators/aut> ?idRef;
    ?p ?o} 
}
GROUP BY ?p
ORDER BY DESC(?frequency)
```


<h4>Outgoing properties of entities related to authors</h4>

```sparql
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX ontome: <https://ontome.net/ontology/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
prefix owl: <http://www.w3.org/2002/07/owl#>


SELECT ?s ?sLabel ?idRef ?biblio
WHERE {
          {
          SELECT ?s ?idRef ?sLabel
            WHERE 
            {
             ?s owl:sameAs ?idRef;
                 rdfs:label ?sLabel.
              FILTER (CONTAINS(STR(?idRef), 'idref')) 
            }
    LIMIT 100
      }
  SERVICE <https://data.idref.fr/sparql> {
  ?si <http://id.loc.gov/vocabulary/relators/aut> ?idRef;
     <http://purl.org/dc/terms/bibliographicCitation> ?biblio} 
}
```

<h4>Frequency of topics</h4>

```sparql
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX ontome: <https://ontome.net/ontology/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
prefix owl: <http://www.w3.org/2002/07/owl#>


SELECT ?topic (COUNT(*) as ?eff)
WHERE {
          {
          SELECT ?s ?idRef ?sLabel
            WHERE 
            {
             ?s owl:sameAs ?idRef;
                 rdfs:label ?sLabel.
              FILTER (CONTAINS(STR(?idRef), 'idref')) 
            }
    # LIMIT 100
      }
  SERVICE <https://data.idref.fr/sparql> {
  ?si <http://id.loc.gov/vocabulary/relators/aut> ?idRef;
     <http://purl.org/dc/elements/1.1/subject> ?topic} 
}
GROUP BY ?topic
ORDER BY DESC(?eff)
```
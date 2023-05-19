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


## Get frequency of instances of owl classes

``` sparql
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT ?class ?label (COUNT(*) as ?eff)
WHERE {
  ?inst a ?class.
  ?class a owl:Class.
  OPTIONAL { ?class rdfs:label ?label}
}
GROUP BY ?class ?label
ORDER BY DESC(?eff)
```


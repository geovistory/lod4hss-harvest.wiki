

## Get frequency of instances of owl classes

``` sparql
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT ?class ?label (COUNT(*) as ?eff)
WHERE {
  ?inst a ?class.
  ### comment next line to have all classes
  ?class a owl:Class.
  OPTIONAL { ?class rdfs:label ?label}
}
GROUP BY ?class ?label
ORDER BY DESC(?eff)
```

## Get frequency of properties
``` sparql
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT ?property ?label (COUNT(*) as ?eff)
WHERE {
  ?s ?property ?o.
  OPTIONAL { ?property rdfs:label ?label}
}
GROUP BY ?property ?label
ORDER BY DESC(?eff)
```

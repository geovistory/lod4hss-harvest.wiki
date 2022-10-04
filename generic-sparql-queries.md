

## Get frequency of instances of owl classes

``` sparql
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT  (STR(?eff) as ?str_eff) (GROUP_CONCAT(?label; SEPARATOR = ' / ')  as ?cct_label)  ?class
WHERE {
{
    SELECT (COUNT(*) as ?eff) ?class ?label
WHERE {
  ?inst a ?class.
  ### comment next line to have all classes
  ?class a owl:Class.
      OPTIONAL { ?class rdfs:label ?label}

}
GROUP BY ?class ?label

}
FILTER(strlen(?label))
   
}
GROUP BY ?class ?eff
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


## Get URI providers and their frequency

``` sparql
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT (count(*) as ?eff) ?hostname WHERE {
  #?s <https://ontome.net/property/1943> ?p
  ?sub owl:sameAs ?uri .
  # filter(contains(str(?uri),"idref"))
  bind(strbefore(strafter(str(?uri),"//"),"/") as ?hostname)
}  group by ?hostname
order by desc(?eff)
limit 10
```


## Exemples d'URI

```sparql
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?sub ?subLabel ?uri WHERE {
  ?sub owl:sameAs ?uri ;
       rdfs:label ?subLabel
   filter(contains(str(?subLabel),"Kepl"))
  # filter(contains(str(?uri),"idref"))
  }  
limit 10
```


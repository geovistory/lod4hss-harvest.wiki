# Connect BNF data

```
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX ontome: <https://ontome.net/ontology/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX n1: <https://ontome.net/ontology/>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
SELECT DISTINCT ?pers ?idref ?uri_about
WHERE {        
{
    SELECT ?pers ?idref ?uri_about
    WHERE {
      { SELECT  ?pers ?idref
    	WHERE {
            ?pers a n1:c21 ;
             owl:sameAs ?idref. 
      FILTER(CONTAINS(STR(?idref), 'idr')) }
       LIMIT 10
    }
          SERVICE <https://data.idref.fr/sparql>
            {
            ?idref owl:sameAs ?bnf.

              FILTER(CONTAINS(STR(?bnf), 'bnf')) 
        BIND(URI(REPLACE(STR(?bnf), 'foaf:Person', 'about')) AS ?uri_about)
            }
          }    
   }  
}
```

asdfasdfa

```
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX ontome: <https://ontome.net/ontology/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX n1: <https://ontome.net/ontology/>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
SELECT ?p (count(*) as ?eff)
WHERE { 
{
   SELECT ?pers ?idref ?uri_about
   WHERE {
     { SELECT  ?pers ?idref
    WHERE {
           ?pers a n1:c21 ;
            owl:sameAs ?idref. 
     FILTER(CONTAINS(STR(?idref), 'idr')) }
      LIMIT 10
   }
         SERVICE <https://data.idref.fr/sparql>
           {
           ?idref owl:sameAs ?bnf.
             FILTER(CONTAINS(STR(?bnf), 'bnf')) 
       BIND(URI(REPLACE(STR(?bnf), 'foaf:Person', 'about')) AS ?uri_about)
           }
         }
   
  }
 
 SERVICE <http://data.bnf.fr/sparql/> {
 ?bnf_about ?p ?o
}
 
}
GROUP BY ?p
ORDER BY DESC(?eff)
```
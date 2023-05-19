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
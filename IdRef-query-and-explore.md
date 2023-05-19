# Generic queries 

## URIs

### Find IdRef sameAs in Geovistory Community Project

#### How many
SELECT  (COUNT(*) as ?frequency)
WHERE 
{
?s owl:sameAs ?idRef
  FILTER (CONTAINS(STR(?idRef), 'idref')) 
}
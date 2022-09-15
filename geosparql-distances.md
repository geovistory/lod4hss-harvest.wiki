
Documentation: [[galbiston](https://github.com/galbiston) /
[geosparql-jena](https://github.com/galbiston/geosparql-jena)](https://github.com/galbiston/geosparql-jena)

PREFIX uni: <http://purl.org/weso/uni/uni.html#>
PREFIX un: <http://www.w3.org/2007/ont/unit#>
PREFIX unit: <http://qudt.org/vocab/unit/>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
prefix geof: <http://www.opengis.net/def/function/geosparql/>
prefix spatialF: <http://jena.apache.org/function/spatial#>
prefix units: <http://www.opengis.net/def/uom/OGC/1.0/>

SELECT (spatialF:distance(?o, ?o1, units:kilometre) as ?dis) ?s ?o ?s1 ?o1 
WHERE {
   ?s geo:hasGeometry/geo:asWKT ?o.
   ?s1 geo:hasGeometry/geo:asWKT ?o1
  FILTER(str(?s) < str(?s1))
  
}



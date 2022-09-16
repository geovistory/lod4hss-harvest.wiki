
# Documentation

[Apache Jena GeoSPARQL](https://jena.apache.org/documentation/geosparql/)

An implementation of GeoSPARQL 1.0 standard for SPARQL query or API.

Integration with Fuseki is provided either by using the [GeoSPARQL assembler](https://jena.apache.org/documentation/geosparql/geosparql-assembler.html) or using the self-contained original [jena-fuseki-geosparql](https://jena.apache.org/documentation/geosparql/geosparql-fuseki.html). In either case, this page describes the GeoSPARQL supported features.



## Measurement units

(Source : [Apache Jena GeoSPARQL](https://jena.apache.org/documentation/geosparql/))

Measurement units use the [OGC Units of Measure 1.0](http://www.opengis.net/def/uom/OGC/1.0/) vocabulary

<p>The following table gives some examples of units that are supported (additional
units can be added to the <code>UnitsRegistry</code> using the <code>javax.measure.Unit</code> API.
These URI are all in the namespace <code>http://www.opengis.net/def/uom/OGC/1.0/</code> and
here use the prefix <code>units</code>.</p>


URI | Description
-- | --
units:kilometre or units:kilometer | Kilometres
units:metre or units:meter | Metres
units:mile or units:statuteMile | Miles
units:degree | Degrees
units:radian | Radians


<p>Full listing of default Units can be found in
<code>org.apache.jena.geosparql.implementation.vocabulary.Unit_URI</code>.</p>

[galbiston](https://github.com/galbiston) /
[geosparql-jena](https://github.com/galbiston/geosparql-jena)





# Examples




``` sparql
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
prefix spatialF: <http://jena.apache.org/function/spatial#>
prefix units: <http://www.opengis.net/def/uom/OGC/1.0/>

SELECT (spatialF:distance(?o, ?o1, units:kilometre) as ?dis) ?s ?o ?s1 ?o1 
WHERE {
   ?s geo:hasGeometry/geo:asWKT ?o.
   ?s1 geo:hasGeometry/geo:asWKT ?o1
  FILTER(str(?s) < str(?s1))
}
```


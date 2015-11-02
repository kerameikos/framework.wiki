The functionality of Kerameikos depends on an RDF triplestore and SPARQL endpoint. Any SPARQL 1.1 compliant endpoint may be used, but Apache Fuseki has been chosen for ease of use, clarity of documentation, and active user base. Any Fuseki version after 1.1 requires Java 7 installed and set as the default JVM on the server.

## 1. Download and Unzip Fuseki
Fuseki's download links and documentation are available at [http://jena.apache.org/documentation/serving_data/](http://jena.apache.org/documentation/serving_data/). Download and unzip Fuseki to the server (e.g., /usr/local/projects). 

## 2. Set up config.ttl
Fuseki can be configured with a Turtle RDF file that contains information about the service names and TDB folder location. Navigate to the Fuseki directory and create or edit config.ttl insert the following service configuration (overwriting what is already there, if necessary).

	@prefix :        <#> .
	@prefix fuseki:  <http://jena.apache.org/fuseki#> .
	@prefix rdf:     <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .

	@prefix rdfs:    <http://www.w3.org/2000/01/rdf-schema#> .
	@prefix tdb:     <http://jena.hpl.hp.com/2008/tdb#> .
	@prefix ja:      <http://jena.hpl.hp.com/2005/11/Assembler#> .

	[] rdf:type fuseki:Server ;
	   fuseki:services (	    
	     <#kerameikos>
	   ) .

	# TDB
	[] ja:loadClass "com.hp.hpl.jena.tdb.TDB" .
	tdb:DatasetTDB  rdfs:subClassOf  ja:RDFDataset .
	tdb:GraphTDB    rdfs:subClassOf  ja:Model .

	# Spatial
	[] ja:loadClass "org.apache.jena.query.spatial.SpatialQuery" .
	spatial:SpatialDataset  rdfs:subClassOf  ja:RDFDataset .
	spatial:SpatialIndexSolr  rdfs:subClassOf  spatial:SpatialIndex .

	## ---------------------------------------------------------------

	<#kerameikos> rdf:type fuseki:Service ;
	    rdfs:label                      "Kerameikos TDB/spatial service" ;
	    fuseki:name                     "kerameikos" ;
	    fuseki:serviceQuery             "query" ;
	    fuseki:serviceQuery             "sparql" ;
	    fuseki:serviceUpdate            "update" ;
	    fuseki:serviceUpload            "upload" ;
	    fuseki:serviceReadGraphStore    "get" ;
	    fuseki:serviceReadWriteGraphStore    "data" ;
	    fuseki:dataset                  <#kerameikos_dataset> ;
		.
	<#kerameikos_tdb> rdf:type      tdb:DatasetTDB ;
	    tdb:location "kerameikos" ;
	    .
	
	<#kerameikos_dataset> rdf:type     spatial:SpatialDataset ;
	    spatial:dataset   <#kerameikos_tdb> ;
	    spatial:index     <#kerameikos_solr> ;
	    .

	<#kerameikos_solr> a spatial:SpatialIndexSolr ;
	    spatial:server <http://localhost:8080/solr/kerameikos-fuseki> ;
	    spatial:definition <#kerameikos_definition> ;
	    .

	<#kerameikos_definition> a spatial:EntityDefinition ;
	    spatial:entityField      "uri" ;
	    spatial:geoField     "geo" ;
	    # custom geo predicates for 1) Latitude/Longitude Format
	    spatial:hasSpatialPredicatePairs (
		 [ spatial:latitude :latitude_1 ; spatial:longitude :longitude_1 ]
		 [ spatial:latitude :latitude_2 ; spatial:longitude :longitude_2 ]
		 ) ;
	    # custom geo predicates for 2) Well Known Text (WKT) Literal
	    #spatial:hasWKTPredicates (:wkt_1 :wkt_2 geosparql:asWKT) ;
	    # custom SpatialContextFactory for 2) Well Known Text (WKT) Literal
	    #spatial:spatialContextFactory
	    #     "com.spatial4j.core.context.jts.JtsSpatialContextFactory"
	    .

**Note:** Ensure that the Solr URL is correct for the kerameikos-fuseki core.

## 3. Edit fuseki startup script
Edit the 'fuseki' shell script and add the following three lines after the commented header and the the first line, 'usage()', around line 75. Update $FUSEKI_HOME as needed.

    FUSEKI_HOME=/usr/local/projects/jena-fuseki-1.1.1
    FUSEKI_CONF=config.ttl
    FUSEKI_ARGS="--localhost --config=$FUSEKI_CONF"

This will make the script load the configuration in config.ttl and allow access to the server by localhost, effectively blocking write traffic from the outside.

## 4. Establish fuseki as a startup service
First copy the fuseki shell script to /etc/init.d. Then execute `sudo update-rc.d fuseki defaults`. Fuseki may now be started with `sudo service fuseki start` and stopped with `sudo service fuseki stop`.
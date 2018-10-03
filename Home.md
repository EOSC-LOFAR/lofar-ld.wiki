### LOFAR LTA DBView

| service | URL |
|---------|-----|
| FAIR Data Point | http://lofar-ld.lofarpipelines-astron.surf-hosted.nl:8080 |
| Virtuoso Conductor (admin) | http://lofar-ld.lofarpipelines-astron.surf-hosted.nl:8890/conductor|
| Virtuoso SPARQL Endpoint | http://lofar-ld.lofarpipelines-astron.surf-hosted.nl:8890/sparql |
| Virtuoso Linked Data/Faceted Browser | http://lofar-ld.lofarpipelines-astron.surf-hosted.nl:8890/fct |

RDF graph IRI: `https://lta-dbview.lofar.eu/`

Example SPARQL query: `SELECT * FROM <https://lta-dbview.lofar.eu/> WHERE {?s ?p ?o}`

See the query results (RDF triples) [here](http://lofar-ld.lofarpipelines-astron.surf-hosted.nl:8890/sparql?default-graph-uri=&query=select+*+from+%3Chttps%3A%2F%2Flta-dbview.lofar.eu%2F%3E+where+%7B%3Fs+%3Fp+%3Fo%7D&should-sponge=&format=text%2Fx-html%2Btr&timeout=0&debug=on) or browse through the data using the Faceted Browser (e.g. starting from [LOFAR](http://lofar-ld.lofarpipelines-astron.surf-hosted.nl:8890/describe/?url=http%3A%2F%2Fdbpedia.org%2Fresource%2FLOFAR&distinct=1&p=1&sid=2&lp=1&op=-1&last=&gp=1), an [observation](http://lofar-ld.lofarpipelines-astron.surf-hosted.nl:8890/describe/?url=http%3A%2F%2Flofar-ld.lofarpipelines-astron.surf-hosted.nl%3A8890%2Fobservation%2F86578&sid=12), [object](http://lofar-ld.lofarpipelines-astron.surf-hosted.nl:8890/describe/?url=http%3A%2F%2Flofar-ld.lofarpipelines-astron.surf-hosted.nl%3A8890%2Fobject%2F11BE94DD0F816E13E053C416A9C3A1BC&sid=19&urilookup=1) or [antenna](http://lofar-ld.lofarpipelines-astron.surf-hosted.nl:8890/describe/?url=http%3A%2F%2Flofar-ld.lofarpipelines-astron.surf-hosted.nl%3A8890%2Fantenna%2FHBA%2BDual%2BInner&sid=12&urilookup=1), listing all [observations](http://lofar-ld.lofarpipelines-astron.surf-hosted.nl:8890/describe/?url=http%3A%2F%2Fwww.ivoa.net%2Frdf%2FVocabularies%2Fvocabularies-20091007%2FIAUT93%2FIAUT93.rdf%23Observations&sid=3), [projects](http://lofar-ld.lofarpipelines-astron.surf-hosted.nl:8890/describe/?url=http%3A%2F%2Fwww.astro.umd.edu%2F~eshaya%2Fastro-onto%2Fowl%2FIVOAO.owl%23project&sid=3) etc.)

Machine-readable descriptions of LOFAR (meta)data, as provided by the FAIR Data Point service, are also available for browsing using the Virtuoso's Faceted Browser:

* [FDP](http://lofar-ld.lofarpipelines-astron.surf-hosted.nl:8890/describe/?url=http%3A%2F%2Flofar-ld.lofarpipelines-astron.surf-hosted.nl%3A8890%2Ffdp&sid=1&urilookup=1)
  * [Catalog](http://lofar-ld.lofarpipelines-astron.surf-hosted.nl:8890/describe/?url=http%3A%2F%2Flofar-ld.lofarpipelines-astron.surf-hosted.nl%3A8890%2Fcatalog%2Fastron-01&sid=1)
    * [Dataset](http://lofar-ld.lofarpipelines-astron.surf-hosted.nl:8890/describe/?url=http%3A%2F%2Flofar-ld.lofarpipelines-astron.surf-hosted.nl%3A8890%2Fdataset%2Flofar-lta-dbview&sid=1)
      * Distribution(s)
        * [SPARQL endpoint](http://lofar-ld.lofarpipelines-astron.surf-hosted.nl:8890/describe/?url=http%3A%2F%2Flofar-ld.lofarpipelines-astron.surf-hosted.nl%3A8890%2Fdistribution%2Flofar-lta-dbview-sparql&sid=1)
        * [RDF dump](http://lofar-ld.lofarpipelines-astron.surf-hosted.nl:8890/describe/?url=http%3A%2F%2Flofar-ld.lofarpipelines-astron.surf-hosted.nl%3A8890%2Fdistribution%2Flofar-lta-dbview-rdfdump&sid=1)
        * [CSV dump](http://lofar-ld.lofarpipelines-astron.surf-hosted.nl:8890/describe/?url=http%3A%2F%2Flofar-ld.lofarpipelines-astron.surf-hosted.nl%3A8890%2Fdistribution%2Flofar-lta-dbview-csvdump&sid=1)
        * [SQL dump](http://lofar-ld.lofarpipelines-astron.surf-hosted.nl:8890/describe/?url=http%3A%2F%2Flofar-ld.lofarpipelines-astron.surf-hosted.nl%3A8890%2Fdistribution%2Flofar-lta-dbview-sqldump&sid=1)


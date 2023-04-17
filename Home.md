### Welcome to the arga-web wiki!

Some background information for understanding how the ARGA backend and frontend systems work and communicate.

## Data architecture

![image](https://user-images.githubusercontent.com/532845/208014430-2ab5840a-d0dc-4f73-95e4-27f29846f30e.png)

DNA Sequence data are ingested via an intermediate file format called [Darwin Core](https://dwc.tdwg.org/) (DwC). The [GBIF/ALA Pipelines](https://github.com/gbif/pipelines/tree/master/livingatlas) data processing code requires the input data to be in the [Darwin Core Archive](https://ipt.gbif.org/manual/en/ipt/2.5/dwca-guide) (DwCA) format and metadata about the dataset must have an entry in the [ALA Collectory](https://collections.ala.org.au/public/show/dr20471) database. 

Data is pre-processed from its raw form into DwCA format via Python scripts (see the [ARGA-data repo](https://github.com/ARGA-Genomes/arga-data)). The DwCA ZIP files are copied over the server where Pipelines is run and then the Pipelines command line tools is used to process the data until the final step, which results in a [SOLR](https://solr.apache.org/guide/8_5/) index running on the SOLR instance for that server.

Currently, the ARGA backend consists of a SOLR index running inside a Docker container. The SOLR web interface is not designed to be available for public requests due to the security risk of someone deleting an index, etc. Therefore 2 of the (readonly) SOLR REST endpoints are exposed  via an NGINX rule. E.g.

https://nectar-arga-dev-4.ala.org.au/api/select?q=Koala

and

https://nectar-arga-dev-4.ala.org.au/api/get?id=5e479f64-2ec8-42a6-b261-17aaf70adcf2

These are used by the frontend app.
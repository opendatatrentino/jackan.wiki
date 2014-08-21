[Introduction](DCAT Access of CKAN repositories#introduction)

[OpenDataDay](DCAT Access of CKAN repositories#open-data-day-software)

[OpenDataDay shortcomings](DCAT Access of CKAN repositories#shortcomings)

[Catalogs interoperability](DCAT Access of CKAN repositories#catalogs-interoperability)

_______________________

### Introduction

It seems like CKAN as of v2.1, only exposes datasets as rdf with DCat vocabulary so it is possible to fetch information about a specific dataset as rdf by just adding '.rdf' to the url. So if the url is this

http://dati.trentino.it/dataset/incidenza-aziende-agricole-con-allevamento-di-ovini

we can easily obtain the rdf:
http://dati.trentino.it/dataset/incidenza-aziende-agricole-con-allevamento-di-ovini.rdf

Other then this it looks like CKAN doesn't offer a SPARQL endpoint nor exposes the entire catalog as Dcat, so I still didn't find a way to get the dataset list in Dcat format. OKFN is working on an extension of CKAN called [CKANEXT-DCAT](https://github.com/okfn/ckanext-dcat), we should check it when it is ready.

To overcome current limitations, Opendataday exposes ckan catalogs metadata as a sparql endpoint, see [OpenDataDay paragraph](DCAT Access of CKAN repositories#open-data-day-software). It seems works in progress is being done to define a spec for this kind of operations, see [Catalogs interoperability paragraph](DCAT Access of CKAN repositories#catalogs-interoperability).

### Open Data Day software

Interestingly, the good people of opendataday do expose our dati.trentino.it as a DCat catalog via a SPARQL endpoint:

http://data.opendataday.it/sparql

You can see the content here: http://data.opendataday.it/resource/dati.trentino

It is also possible to navigate it via LODLive:

http://lodlive.it/?http://data.opendataday.it/resource/dati.trentino

The code to triplify the repository in Dcat format is in these two projects,  todo determine the relation between the them

https://github.com/dvcama/ckan2triples

https://github.com/dvcama/ckanExport2triples/

#### Shortcomings
Taking as example "Bollettino meteorologico locale (di Valle): 

Original: http://dati.trentino.it/api/rest/dataset/bollettino-meteorologico-locale

Opendataday: http://data.opendataday.it/page/dati.trentino/bollettino-meteorologico-locale

* Their Node.js scripts don't save the "extras" field (that is, the province metadata) 
* dct:created  ==  "metadata_created"
* dct:modified == "metadata_modified"
* in our ckan, "metadata_created":"2013-03-04T16:01:55.653248"  might correspond to the metadata of  "Data di aggiornamento":"04/03/2013"
    * There is no other correspondence btween ckan and provincia metadata dates within the ckan json response.

### Catalogs interoperability

In the [dataprotocols.org](http://www.dataprotocols.org/en/latest/) website, there is a link to [Data Catalog Interoperability Protoco](http://spec.datacatalogs.org/) (DCIP) which looks interesting. It defines REST apis to get datasets list from a catalog with a DCAT vocabulary. At the moment of this writing the spec is at 1.0-beta.2 . Might be in the future CKAN will adopt it, we should check it.



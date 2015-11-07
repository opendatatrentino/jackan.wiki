[Introduction](DCAT Access of CKAN repositories#introduction)

[Catalogs interoperability](DCAT Access of CKAN repositories#catalogs-interoperability)

_______________________

### Introduction

It seems like CKAN as of v2.1, only exposes datasets as rdf with DCat vocabulary so it is possible to fetch information about a specific dataset as rdf by just adding '.rdf' to the url. So if the url is this

http://dati.trentino.it/dataset/incidenza-aziende-agricole-con-allevamento-di-ovini

we can easily obtain the rdf:
http://dati.trentino.it/dataset/incidenza-aziende-agricole-con-allevamento-di-ovini.rdf

Other then this it looks like CKAN doesn't offer a SPARQL endpoint nor exposes the entire catalog as Dcat, so I still didn't find a way to get the dataset list in Dcat format. OKFN is working on an extension of CKAN called [CKANEXT-DCAT](https://github.com/okfn/ckanext-dcat), we should check it when it is ready.

### Catalogs interoperability

In the [dataprotocols.org](http://www.dataprotocols.org/en/latest/) website, there is a link to [Data Catalog Interoperability Protoco](http://spec.datacatalogs.org/) (DCIP) which looks interesting. It defines REST apis to get datasets list from a catalog with a DCAT vocabulary. At the moment of this writing the spec is at 1.0-beta.2 . Might be in the future CKAN will adopt it, we should check it.



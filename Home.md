<<<<<<< HEAD

<p align="center">
<img alt="Jackan" src="https://github.com/opendatatrentino/jackan/blob/master/docs/img/jackan-logo-200px.png" width="150px">
</p>

[Guidelines](#guidelines)

[Maven snapshots](#maven-snapshots)

[Testing](#testing)

[Portals to test](#portals-to-test)


___________________________


In this wiki we only put information about development of Jackan. For usage information please refer to [the project website](http://opendatatrentino.github.io/jackan)


For information about CKAN API and DCAT see the right sidebar.


### Guidelines

For contributing to Jackan we follow the same guidelines and procedures described in <a href="https://github.com/opendatatrentino/tod-commons/wiki" target="_blank">tod-commons wiki</a>


### Maven snapshots

WARNING: THIS IS A DEVELOPMENT VERSION THAT CAN CHANGE AT ANY TIME, DO NOT USE IT IN PRODUCTION

To use snapshots version in Maven, add this to your pom.xml:

```
  <repositories>
    <repository>
        <id>sonatype-nexus-snapshots</id>
        <name>project</name>
        <url>https://oss.sonatype.org/content/repositories/snapshots/</url>            
    </repository>        
</repositories>
```

in the _dependencies_ section, add:

```        
    <dependency>
      <groupId>eu.trentorise.opendata</groupId>
      <artifactId>jackan</artifactId>
      <version>0.4.0-SNAPSHOT</version>
    </dependency>
```


#### Snapshot deployment 
Snapshot deployment is done on Sonatype: https://oss.sonatype.org/content/repositories/snapshots/eu/trentorise/opendata/jackan/

```
    mvn clean deploy
```

### Testing

There are normal Junit tests and also integration tests. JUnit tests are run during build process while integration tests are run in the proper Maven integration-test phase. Integration tests all have filenames ending with _IT.java_

To run the integration tests:

```

mvn integration-test

```

In order to tune logging for your needs and for the tests that write into catalogs to work you need to:

1. Copy *.properties files of the folder _[src/test/resources](https://github.com/opendatatrentino/jackan/tree/master/src/test/resources)_ into the folder _[conf](https://github.com/opendatatrentino/jackan/tree/master/conf)_ in the root of the project
2. Edit the file _conf/jackan.test.properties_ with your catalog credentials


### Portals to test

As reference portals we take [dati.trentino.it](http://dati.trentino.it/) and [dati.toscana.it](http://dati.toscana.it/) . All reading tests must pass for these catalogs. For writing tests, we currently only test against dati.trentino.it version. In the future we might set up some travis build that downloads latest ckan and writes into it.

Further portals we will consider for testing are listed in [ckan-instances.txt](https://github.com/opendatatrentino/jackan/blob/master/src/test/resources/ckan-instances.txt) file. There is also available [a complete report](http://opendatatrentino.github.io/jackan/reports/latest/) with test runs for all these catalogs made by [CkanTestReporter app](https://github.com/opendatatrentino/jackan/blob/master/src/test/java/eu/trentorise/opendata/jackan/test/ckan/CkanTestReporter.java).

#### Multilingual portals

Switzerland has a pilot CKAN portal: 

http://www.opendata.admin.ch

It's interesting because it has multilingual data, for example here you have same dataset description in 4 languages (!):
<a href="http://www.opendata.admin.ch/de/dataset/ch-swisstopo-vd-ortschaftenverzeichnis_plz" target="_blank">German</a>
<a href="http://www.opendata.admin.ch/fr/dataset/ch-swisstopo-vd-ortschaftenverzeichnis_plz" target="_blank">French</a>
<a href="http://www.opendata.admin.ch/en/dataset/ch-swisstopo-vd-ortschaftenverzeichnis_plz" target="_blank">English</a>
<a href="http://www.opendata.admin.ch/it/dataset/ch-swisstopo-vd-ortschaftenverzeichnis_plz" target="_blank">Italian</a>

Multilingual info doesn't seem exposed in the api: (at least <a href="http://www.opendata.admin.ch/api/3/action/package_show?id=ch-swisstopo-vd-ortschaftenverzeichnis_plz" target="_blank">
Switlerland's 'default'</a> one and <a href="http://www.opendata.admin.ch/en/dataset/ch-swisstopo-vd-ortschaftenverzeichnis_plz" target="_blank"> '/en' </a> one)

Vanilla CKAN has so called <a href="http://docs.ckan.org/en/1117-start-new-test-suite/multilingual.html" target="_blank"> Multilingual extension </a>, but Canadian open data devs say <a href="https://github.com/ckan/ckan/wiki/Multilingual-Datasets,-the-Government-of-Canada-approach" target="_blank">they had to build a new extension </a> from scratch to handle multilinguism properly.
=======

<p align="center">
<img alt="Jackan" src="https://github.com/opendatatrentino/jackan/blob/master/docs/img/jackan-logo-200px.png" width="150px">
</p>

[Guidelines](#guidelines)

[Maven snapshots](#maven-snapshots)

[Testing](#testing)

[Portals to test](#portals-to-test)


___________________________


In this wiki we only put information about development of Jackan. For usage information please refer to [the project website](http://opendatatrentino.github.io/jackan)


For information about CKAN API and DCAT see the right sidebar.


### Guidelines

For contributing to Jackan we follow the same guidelines and procedures described in <a href="https://github.com/opendatatrentino/odt-commons/wiki" target="_blank">odt-commons wiki</a>

In general we don't aim to cover all ckan api, if there are two ways to obtain the same result we just implement one and make sure it works.

### Maven snapshots

WARNING: THIS IS A DEVELOPMENT VERSION THAT CAN CHANGE AT ANY TIME, DO NOT USE IT IN PRODUCTION

To use snapshots version in Maven, add this to your pom.xml:

```
  <repositories>
    <repository>
        <id>sonatype-nexus-snapshots</id>
        <name>project</name>
        <url>https://oss.sonatype.org/content/repositories/snapshots/</url>            
    </repository>        
</repositories>
```

in the _dependencies_ section, add:

```        
    <dependency>
      <groupId>eu.trentorise.opendata</groupId>
      <artifactId>jackan</artifactId>
      <version>0.4.1-SNAPSHOT</version>
    </dependency>
```


#### Snapshot deployment 
Snapshot deployment is done on Sonatype: https://oss.sonatype.org/content/repositories/snapshots/eu/trentorise/opendata/jackan/

```
    mvn clean deploy
```

### Testing

There are normal Junit tests and also integration tests. JUnit tests are run during build process while integration tests are run in the proper Maven integration-test phase. Integration tests all have filenames ending with _IT.java_

To run the integration tests:

```

mvn integration-test

```

In order to tune logging for your needs and for the tests that write into catalogs to work you need to:

1. Copy *.properties files of the folder _[src/test/resources](https://github.com/opendatatrentino/jackan/tree/master/src/test/resources)_ into the folder _[conf](https://github.com/opendatatrentino/jackan/tree/master/conf)_ in the root of the project
2. Edit the file _conf/jackan.test.properties_ with your catalog credentials


### Portals to test

As reference portals we take [dati.trentino.it](http://dati.trentino.it/) and [dati.toscana.it](http://dati.toscana.it/) . All reading tests must pass for these catalogs. For writing tests, we currently only test against dati.trentino.it version. In the future we might set up some travis build that downloads latest ckan and writes into it. Sometimes we also test against latest ckan in [demo.ckan.org](http://demo.ckan.org/user/jackan).

Further portals we will consider for testing are listed in [ckan-instances.txt](https://github.com/opendatatrentino/jackan/blob/master/src/test/resources/ckan-instances.txt) file. There is also available [a complete report](http://opendatatrentino.github.io/jackan/reports/latest/) with test runs for all these catalogs made by [CkanTestReporter app](https://github.com/opendatatrentino/jackan/blob/master/src/test/java/eu/trentorise/opendata/jackan/test/ckan/CkanTestReporter.java).

#### Multilingual portals

Switzerland has a pilot CKAN portal: 

http://www.opendata.admin.ch

It's interesting because it has multilingual data, for example here you have same dataset description in 4 languages (!):
<a href="http://www.opendata.admin.ch/de/dataset/ch-swisstopo-vd-ortschaftenverzeichnis_plz" target="_blank">German</a>
<a href="http://www.opendata.admin.ch/fr/dataset/ch-swisstopo-vd-ortschaftenverzeichnis_plz" target="_blank">French</a>
<a href="http://www.opendata.admin.ch/en/dataset/ch-swisstopo-vd-ortschaftenverzeichnis_plz" target="_blank">English</a>
<a href="http://www.opendata.admin.ch/it/dataset/ch-swisstopo-vd-ortschaftenverzeichnis_plz" target="_blank">Italian</a>

Multilingual info doesn't seem exposed in the api: (at least <a href="http://www.opendata.admin.ch/api/3/action/package_show?id=ch-swisstopo-vd-ortschaftenverzeichnis_plz" target="_blank">
Switlerland's 'default'</a> one and <a href="http://www.opendata.admin.ch/en/dataset/ch-swisstopo-vd-ortschaftenverzeichnis_plz" target="_blank"> '/en' </a> one)

Vanilla CKAN has so called <a href="http://docs.ckan.org/en/1117-start-new-test-suite/multilingual.html" target="_blank"> Multilingual extension </a>, but Canadian open data devs say <a href="https://github.com/ckan/ckan/wiki/Multilingual-Datasets,-the-Government-of-Canada-approach" target="_blank">they had to build a new extension </a> from scratch to handle multilinguism properly.
>>>>>>> 8b38a44db304a5fe8a6e622a9ca480b683c51ca3

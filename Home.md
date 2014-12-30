Welcome to Jackan wiki!

Jackan is a Java client library for CKAN catalogs. The project is in developing stage. For a roadmap, see [project issues](https://github.com/opendatatrentino/Jackan/issues). 

[General info](Home#general-information)

[Usage](Home#usage)

[Testing](Home#testing)

[Contributing](Home#contributing)
___________________________

### General information

Jackan supports installations of Ckan >= 2.2a. Jackan is versioned according to [semantic versioning](http://semver.org/). For serialization Jackson library annotations are used. Field names use Java-like camelcase, so to have i.e. _authorEmail_ instead of author_email as found in the REST API. Fields known to be possibly _null_ in the CKAN API are marked with JSR-305 _@Nullable_ annotation. 

In the wiki you can also find [[some notes about CKAN api | CKAN-API]]. For other Java clients, see [[Other resources | OtherResources]] page.


### Usage

#### SNAPSHOTS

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

#### Get the dataset list of dati.trentino.it:
Test code can be found in [TestApp.java](https://github.com/opendatatrentino/Jackan/blob/master/src/test/java/eu/trentorise/opendata/jackan/test/ckan/TestApp.java)

```

import eu.trentorise.opendata.jackan.JackanException;
import eu.trentorise.opendata.jackan.ckan.CkanClient;

public class App {
    public static void main( String[] args )
    {        
        CkanClient cc = new CkanClient("http://dati.trentino.it");        
        System.out.println(cc.getDatasetList());               
    }
}
```

#### Get list of first 10 datasets of dati.trentino.it and print their resources:

```
import eu.trentorise.opendata.jackan.ckan.CkanClient;
import eu.trentorise.opendata.jackan.ckan.CkanDataset;
import eu.trentorise.opendata.jackan.ckan.CkanResource;
import java.util.List;

public class App 
{
    public static void main( String[] args )
    {
        
        CkanClient cc = new CkanClient("http://dati.trentino.it");
        
        List<String> ds = cc.getDatasetList(10, 0);
        
        for (String s : ds){
            System.out.println();
            System.out.println("DATASET: " + s);
            CkanDataset d = cc.getDataset(s);            
            System.out.println("  RESOURCES:");
            for (CkanResource r : d.getResources()){                
                System.out.println("    " + r.getName());
                System.out.println("    FORMAT: " + r.getFormat());
                System.out.println("       URL: " + r.getUrl());
            }
        }
    }
}
```
Should give something like this:

```

DATASET: abitazioni
  RESOURCES:
    abitazioni
    FORMAT: JSON
       URL: http://www.statweb.provincia.tn.it/INDICATORISTRUTTURALISubPro/exp.aspx?idind=133&info=d&fmt=json
    abitazioni
    FORMAT: CSV
       URL: http://dati.trentino.it/storage/f/2013-06-16T113651/_lcmGkp.csv
    numero-di-abitazioni
    FORMAT: JSON
       URL: http://www.statweb.provincia.tn.it/INDICATORISTRUTTURALISubPro/exp.aspx?ntab=Sub_Numero_Abitazioni&info=d&fmt=json
    numero-di-abitazioni
    FORMAT: CSV
       URL: http://dati.trentino.it/storage/f/2013-06-16T113652/_yWBmJG.csv

DATASET: abitazioni-occupate
  RESOURCES:
    abitazioni-occupate
    FORMAT: JSON
       URL: http://www.statweb.provincia.tn.it/INDICATORISTRUTTURALISubPro/exp.aspx?idind=134&info=d&fmt=json
    abitazioni-occupate
    FORMAT: CSV
       URL: http://dati.trentino.it/storage/f/2013-06-16T113653/_iaMMc2.csv
    numero-di-abitazioni-occupate
    FORMAT: JSON
       URL: http://www.statweb.provincia.tn.it/INDICATORISTRUTTURALISubPro/exp.aspx?ntab=Sub_Numero_Abitazioni_Occupate&info=d&fmt=json
    numero-di-abitazioni-occupate
    FORMAT: CSV
       URL: http://dati.trentino.it/storage/f/2013-06-16T113654/__lLACk.csv

...

```

#### Search datasets filtering by tags and groups:

```
import eu.trentorise.opendata.jackan.ckan.CkanClient;
import eu.trentorise.opendata.jackan.ckan.CkanDataset;
import eu.trentorise.opendata.jackan.ckan.CkanQuery;

public class TestApp 
{
          
    public static void main( String[] args )
    {
        CkanQuery query = CkanQuery.filter().byTagNames("settori economici", "agricoltura").byGroupNames("conoscenza");
        
        List<CkanDataset> filteredDatasets = cc.searchDatasets(query, 10, 0).getResults();
        
        for (CkanDataset d : filteredDatasets){
            System.out.println();
            System.out.println("DATASET: " + d.getName());           
        } 
    }
}
```

Should give something like this:

```

DATASET: produzione-di-mele

DATASET: produzione-di-uva-da-vino

DATASET: produzione-lorda-vendibile-frutticoltura

DATASET: produzione-lorda-vendibile-viticoltura

DATASET: produzione-lorda-vendibile-zootecnia

DATASET: produzione-lorda-vendibile-silvicoltura
```

### Testing

There are normal Junit tests and also integration tests. JUnit tests are run during build process while integration tests are run in the proper Maven integration-test phase. Integration tests all have filenames ending with _ITCase.java_

To run the integration tests: 

```

mvn integration-test

```

In order for the tests that write into catalogs to work you need to:

1. Copy the content of the folder _src\test\resources\conf-template_ into the folder _src\test\resources\conf_
2. Edit the file _jackan-test.properties_ with your catalog credentials




Quick tests that worked in OpenDataRise:

http://dati.comune.matera.it

http://dati.toscana.it

http://data.gov.uk (careful, data.gov.uk resource name is null, they use description field instead O_o)

Failed tests:

http://www.opendata.provincia.roma.it  got org.apache.http.client.HttpResponseException: Bad Request


### Contributing

We follow Google's <a href="http://google-styleguide.googlecode.com/svn/trunk/javaguide.html#s5.3-camel-case">naming coding style</a>. When a feature is not satisfactorily covered by vanilla Java 6 we use <a href="https://github.com/google/guava"> Guava library </a>. Code must work in a Java 6 environment.
 
#### Snapshot deployment 
Snapshot deployment is done on Sonatype: https://oss.sonatype.org/content/repositories/snapshots/eu/trentorise/opendata/jackan/

```
    mvn clean deploy
```

Welcome to Jackan wiki!

Jackan is a Java client library for CKAN catalogs. The project is in developing stage. For a roadmap, see [project issues](https://github.com/opendatatrentino/Jackan/issues). 

Jackan supports installations of Ckan >= 2.2a. For serialization Jackson library annotations are used. Field names use Java-like camelcase, so to have i.e. _authorEmail_ instead of _author_email_ as found in the REST API. Fields known to be possibly _null_ in the CKAN API are marked with JSR-305 _@Nullable_ annotation. Testing is done with JUnit.

In the wiki you can also find [[some notes about CKAN api | CKAN-API]]. For other Java clients, see [[Other resources | OtherResources]] page.


### Testing

There are normal Junit tests and integration tests, which all have filenames ending with ITCase.java

JUnit tests are run during build process. Integration tests are run in the proper Maven integration-test phase.

To run the integration tests: 

```

mvn integration-test

```

### Deploying

Snapshot deployment is done on Sonatype: https://oss.sonatype.org/content/repositories/snapshots/eu/trentorise/opendata/Jackan/

```
    mvn clean deploy
```




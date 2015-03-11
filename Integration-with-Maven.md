Integration with Maven
======================

The following page describes how to integrate *OpenEstate-IO* into your
[Maven](http://maven.apache.org/) project.


Register the repository
-----------------------

Register the following repository to get **releases** of *OpenEstate-IO*:

```xml
<repositories>
  <repository>
    <id>OpenEstate.org</id>
    <name>OpenEstate.org</name>
    <url>http://maven.openestate.org/</url>
    <releases>
      <enabled>true</enabled>
      <checksumPolicy>fail</checksumPolicy>
    </releases>
  </repository>
</repositories>
```

Register the following repository to get **snapshots** of *OpenEstate-IO*:

```xml
<repositories>
  <repository>
    <id>OpenEstate.org</id>
    <name>OpenEstate.org</name>
    <url>http://maven.openestate.org/</url>
    <snapshots>
      <enabled>true</enabled>
      <checksumPolicy>fail</checksumPolicy>
    </snapshots>
  </repository>
</repositories>
```


Add dependencies
----------------

Add one of the following dependencies to your project's `pom.xml` according to
the format, that you want to implement:

```xml
<dependency>
  <groupId>org.openestate.io</groupId>
  <artifactId>OpenEstate-IO-CasaIT</artifactId>
  <version>1.0-SNAPSHOT</version>
</dependency>

<dependency>
  <groupId>org.openestate.io</groupId>
  <artifactId>OpenEstate-IO-DaftIE</artifactId>
  <version>1.0-SNAPSHOT</version>
</dependency>

<dependency>
  <groupId>org.openestate.io</groupId>
  <artifactId>OpenEstate-IO-IDX</artifactId>
  <version>1.0-SNAPSHOT</version>
</dependency>

<dependency>
  <groupId>org.openestate.io</groupId>
  <artifactId>OpenEstate-IO-ImmobiliareIT</artifactId>
  <version>1.0-SNAPSHOT</version>
</dependency>

<dependency>
  <groupId>org.openestate.io</groupId>
  <artifactId>OpenEstate-IO-ImmoXML</artifactId>
  <version>1.0-SNAPSHOT</version>
</dependency>

<dependency>
  <groupId>org.openestate.io</groupId>
  <artifactId>OpenEstate-IO-IS24-CSV</artifactId>
  <version>1.0-SNAPSHOT</version>
</dependency>

<dependency>
  <groupId>org.openestate.io</groupId>
  <artifactId>OpenEstate-IO-IS24-XML</artifactId>
  <version>1.0-SNAPSHOT</version>
</dependency>

<dependency>
  <groupId>org.openestate.io</groupId>
  <artifactId>OpenEstate-IO-Kyero</artifactId>
  <version>1.0-SNAPSHOT</version>
</dependency>

<dependency>
  <groupId>org.openestate.io</groupId>
  <artifactId>OpenEstate-IO-OpenImmo</artifactId>
  <version>1.0-SNAPSHOT</version>
</dependency>

<dependency>
  <groupId>org.openestate.io</groupId>
  <artifactId>OpenEstate-IO-Trovit</artifactId>
  <version>1.0-SNAPSHOT</version>
</dependency>

<dependency>
  <groupId>org.openestate.io</groupId>
  <artifactId>OpenEstate-IO-WisIT</artifactId>
  <version>1.0-SNAPSHOT</version>
</dependency>
```


Happy coding
------------

From now on you can use *OpenEstate-IO* within your application. Have a look at
the [[usage page|Usage-in-General]] for some example code.

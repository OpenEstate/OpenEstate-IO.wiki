How to use *casa.it* format
===========================


Reading XML in *casa.it* format
-------------------------------

The class `org.openestate.io.casa_it.CasaItUtils` provides a static
`createDocument()` function to read XML data in *casa.it* format from a
`java.io.File`, `java.io.InputStream`, `java.lang.String` or
`org.w3c.dom.Document` into a `org.openestate.io.daft_ie.CasaItDocument`.

```java
import java.io.File;
import org.apache.commons.lang3.StringUtils;
import org.openestate.io.casa_it.CasaItDocument;
import org.openestate.io.casa_it.CasaItUtils;
import org.openestate.io.casa_it.xml.Container;

public static void main( String[] args )
{
  if (args.length<1)
  {
    System.err.println( "No file was specified!" );
    System.exit( 1 );
  }

  // read file into a CasaItDocument
  CasaItDocument doc = CasaItUtils.createDocument( new File( args[0] ) );

  // convert CasaItDocument into a Java object
  Container container = doc.toObject();

  // now we can access the XML content through ordinary Java objects
  if (container.getRealestateitems()!=null)
  {
    for (Container.Realestateitems.Realestate obj : container.getRealestateitems().getRealestate())
    {
      // get object nr
      String objectNr = StringUtils.trimToNull( obj.getReference() );
      if (objectNr==null) objectNr = "???";

      // get object title
      String objectTitle = (obj.getDescription()!=null)?
        StringUtils.trimToNull( obj.getDescription().getValue() ): null;
      if (objectTitle==null) objectTitle = "???";

      // print object informations to console
      System.out.println( "> found object '" + objectNr + "' "
        + "with title '" + objectTitle + "'" );
    }
  }
}
```

See a full example at [`CasaItReadingExample.java`](https://github.com/OpenEstate/OpenEstate-IO/blob/develop/Examples/src/main/java/org/openestate/io/examples/CasaItReadingExample.java).


Accessing XML data in *casa.it* format
--------------------------------------

The class `org.openestate.io.casa_it.xml.Container` is equivalent to a
`<container>` root element in a *casa.it* document. For example the following
code creates a *casa.it* document programmatically:

```java
import java.math.BigDecimal;
import java.math.BigInteger;
import org.apache.commons.lang3.RandomStringUtils;
import org.apache.commons.lang3.RandomUtils;
import org.apache.commons.lang3.StringUtils;
import org.openestate.io.casa_it.CasaItUtils;
import org.openestate.io.casa_it.xml.Container;
import org.openestate.io.casa_it.xml.Container.Realestateitems.Realestate;
import org.openestate.io.casa_it.xml.Container.Realestateitems.Realestate.Images.Advertismentimage;

public static void main( String[] args )
{
  // create a Container object with some example data
  // this object corresponds to the <container> root element in XML
  Container container = CasaItUtils.getFactory().createContainer();
  container.setRealestateitems( CasaItUtils.getFactory().createContainerRealestateitems() );

  // append some example objects to the Container object
  container.getRealestateitems().getRealestate().add( createRealestate() );
  container.getRealestateitems().getRealestate().add( createRealestate() );
  container.getRealestateitems().getRealestate().add( createRealestate() );

  // now make something useful with the object
}

protected static Realestate createRealestate()
{
  // create an example real estate
  Realestate obj = CasaItUtils.getFactory().createContainerRealestateitemsRealestate();
  obj.setAction( BigInteger.ONE );
  obj.setAgencycode( 0 );
  obj.setBathrooms( BigInteger.valueOf( RandomUtils.nextLong( 1, 5 ) ) );
  obj.setCondition( BigInteger.ONE );
  obj.setContracttype( BigInteger.ONE );
  obj.setFloor( BigInteger.valueOf( RandomUtils.nextLong( 1, 5 ) ) );
  obj.setHasbalcony( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setHasterrace( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setHeatingtype( BigInteger.ONE );
  obj.setHousetypology( BigInteger.ONE );
  obj.setOccupationstate( BigInteger.ONE );
  obj.setRealestatetype( BigInteger.ONE );
  obj.setReference( RandomStringUtils.randomAlphanumeric( 5 ) );
  obj.setReferenceID( RandomUtils.nextInt( 1, 1000 ) );
  obj.setRooms( BigInteger.valueOf( RandomUtils.nextLong( 1, 10 ) ) );
  obj.setSize( BigInteger.valueOf( RandomUtils.nextLong( 50, 5000 ) ));

  obj.setAddress( CasaItUtils.getFactory().createContainerRealestateitemsRealestateAddress() );
  obj.getAddress().setCity( "Berlin" );
  obj.getAddress().setNumber( "123" );
  obj.getAddress().setStreet( "example street" );
  obj.getAddress().setZip( "12345" );
  obj.getAddress().setZone( "Berlin" );

  obj.setBox( CasaItUtils.getFactory().createContainerRealestateitemsRealestateBox() );
  obj.getBox().setSize( BigInteger.valueOf( RandomUtils.nextLong( 50, 1000 ) ) );
  obj.getBox().setType( BigInteger.ONE );

  obj.setBuilding( CasaItUtils.getFactory().createContainerRealestateitemsRealestateBuilding() );
  obj.getBuilding().setAge( BigInteger.valueOf( RandomUtils.nextLong( 5, 50 ) ) );
  obj.getBuilding().setExpenses( BigDecimal.valueOf( RandomUtils.nextDouble( 1000, 1000000 ) ) );
  obj.getBuilding().setHaslift( RandomUtils.nextInt( 0, 2 )==1 );
  obj.getBuilding().setTotalfloors( BigInteger.valueOf( RandomUtils.nextLong( 1, 5 ) ) );
  obj.getBuilding().setUnits( BigInteger.ONE );

  obj.setConfiguration( CasaItUtils.getFactory().createContainerRealestateitemsRealestateConfiguration() );
  obj.getConfiguration().setIsaddressvisibleonsite( RandomUtils.nextInt( 0, 2 )==1 );
  obj.getConfiguration().setIsmapvisible( RandomUtils.nextInt( 0, 2 )==1 );
  obj.getConfiguration().setIsrealestatevisibleonmap( RandomUtils.nextInt( 0, 2 )==1 );

  obj.setDescription( CasaItUtils.getFactory().createContainerRealestateitemsRealestateDescription() );
  obj.getDescription().setValue( "a nice little description for the object" );

  obj.setGarden( CasaItUtils.getFactory().createContainerRealestateitemsRealestateGarden() );
  obj.getGarden().setSize( BigInteger.valueOf( RandomUtils.nextLong( 10, 100 ) ) );
  obj.getGarden().setType( BigInteger.ONE );

  obj.setGooglemapcoordinate( CasaItUtils.getFactory().createContainerRealestateitemsRealestateGooglemapcoordinate() );
  obj.getGooglemapcoordinate().setLatitude( RandomUtils.nextDouble( 0, 90 ) );
  obj.getGooglemapcoordinate().setLatitudemapcenter( RandomUtils.nextDouble( 0, 90 ) );
  obj.getGooglemapcoordinate().setLongitude( RandomUtils.nextDouble( 0, 90 ) );
  obj.getGooglemapcoordinate().setLongitudemapcenter( RandomUtils.nextDouble( 0, 90 ) );
  obj.getGooglemapcoordinate().setMapzoom( 10 );

  obj.setImages( CasaItUtils.getFactory().createContainerRealestateitemsRealestateImages() );
  obj.getImages().getAdvertismentimage().add( createAdvertismentimage() );
  obj.getImages().getAdvertismentimage().add( createAdvertismentimage() );
  obj.getImages().getAdvertismentimage().add( createAdvertismentimage() );

  obj.setPrice( CasaItUtils.getFactory().createContainerRealestateitemsRealestatePrice() );
  obj.getPrice().setMax( BigDecimal.valueOf( RandomUtils.nextDouble( 1000, 1000000 ) ) );
  obj.getPrice().setMin( BigDecimal.valueOf( RandomUtils.nextDouble( 1000, 1000000 ) ) );
  obj.getPrice().setValue( BigDecimal.valueOf( RandomUtils.nextDouble( 1000, 1000000 ) ) );

  return obj;
}

protected static Advertismentimage createAdvertismentimage()
{
  Advertismentimage img = CasaItUtils.getFactory().createContainerRealestateitemsRealestateImagesAdvertismentimage();
  img.setImagetype( "image/jpeg" );
  img.setPath( "image-" + RandomStringUtils.randomNumeric( 3 ) + ".jpg" );
  return img;
}
```

See a full example at [`CasaItWritingExample.java`](https://github.com/OpenEstate/OpenEstate-IO/blob/develop/Examples/src/main/java/org/openestate/io/examples/CasaItWritingExample.java).


Writing XML in *casa.it* format
-------------------------------

After a `org.openestate.io.casa_it.xml.Container` object was created, it can be
converted into a `org.openestate.io.casa_it.CasaItDocument` with the static
`newDocument()` function.

The class `org.openestate.io.casa_it.CasaItDocument` provides a `toXml()`
function, that finally writes the contents of the `Container` object as XML
into a `java.io.File`, `java.io.OutputStream` or `java.io.Writer`.

```java
import java.io.File;
import org.openestate.io.casa_it.CasaItDocument;
import org.openestate.io.casa_it.xml.Container;

protected static void write( Container container, File file )
{
  try
  {
    CasaItDocument doc = CasaItDocument.newDocument( container );
    doc.toXml( file );
  }
  catch (Exception ex)
  {
    System.err.println( "Can't write document into a file!" );
    System.err.println( "> " + ex.getLocalizedMessage(), ex );
    System.exit( 1 );
  }
}
```

See a full example at [`CasaItWritingExample.java`](https://github.com/OpenEstate/OpenEstate-IO/blob/develop/Examples/src/main/java/org/openestate/io/examples/CasaItWritingExample.java).

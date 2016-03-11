How to use *daft.ie* format
===========================


Reading XML in *daft.ie* format
-------------------------------

The class `org.openestate.io.daft_ie.DaftIeUtils` provides a static
`createDocument()` function to read XML data in *daft.ie* format from a
`java.io.File`, `java.io.InputStream`, `java.lang.String` or
`org.w3c.dom.Document` into a `org.openestate.io.daft_ie.DaftIeDocument`.

```java
import java.io.File;
import org.apache.commons.lang3.StringUtils;
import org.openestate.io.daft_ie.DaftIeDocument;
import org.openestate.io.daft_ie.DaftIeUtils;
import org.openestate.io.daft_ie.xml.Daft;
import org.openestate.io.daft_ie.xml.OverseasRentalAdType;
import org.openestate.io.daft_ie.xml.OverseasSaleAdType;

public static void main( String[] args )
{
  if (args.length<1)
  {
    System.err.println( "No file was specified!" );
    System.exit( 1 );
  }

  // read file into a DaftIeDocument
  DaftIeDocument doc = DaftIeUtils.createDocument( new File( args[0] ) );

  // convert DaftIeDocument into a Java object
  Daft daft = doc.toObject();

  // now we can access the XML content through ordinary Java objects

  // process overseas rental
  if (daft.getOverseasRental()!=null)
  {
    for (OverseasRentalAdType ad : daft.getOverseasRental().getOverseasRentalAd())
    {
      // get object nr
      String objectNr = StringUtils.trimToNull( ad.getExternalId() );
      if (objectNr==null) objectNr = "???";

      // get object description
      String objectInfo = StringUtils.trimToNull( ad.getDescription() );
      if (objectInfo==null) objectInfo = "???";

      // print object informations to console
      System.out.println( "> found object "
        + "'" + objectNr + "' for rent: " + objectInfo );
    }
  }

  // process overseas sales
  if (daft.getOverseasSales()!=null)
  {
    for (OverseasSaleAdType ad : daft.getOverseasSales().getOverseasSaleAd())
    {
      // get object nr
      String objectNr = StringUtils.trimToNull( ad.getExternalId() );
      if (objectNr==null) objectNr = "???";

      // get object description
      String objectInfo = StringUtils.trimToNull( ad.getDescription() );
      if (objectInfo==null) objectInfo = "???";

      // print object informations to console
      System.out.println( "> found object "
        + "'" + objectNr + "' for sale: " + objectInfo );
    }
  }
}
```

See a full example at [`DaftIeReadingExample.java`](https://github.com/OpenEstate/OpenEstate-IO/blob/develop/Examples/src/main/java/org/openestate/io/examples/DaftIeReadingExample.java).


Accessing XML data in *daft.ie* format
--------------------------------------

The class `org.openestate.io.daft_ie.xml.Daft` is equivalent to a
`<daft>` root element in a *daft.ie* document. For example the following
code creates a *daft.ie* document programmatically:

```java
import java.net.MalformedURLException;
import java.net.URL;
import java.util.Calendar;
import org.apache.commons.lang3.RandomStringUtils;
import org.apache.commons.lang3.RandomUtils;
import org.apache.commons.lang3.StringUtils;
import org.openestate.io.daft_ie.DaftIeUtils;
import org.openestate.io.daft_ie.xml.CommercialType;
import org.openestate.io.daft_ie.xml.Daft;
import org.openestate.io.daft_ie.xml.HouseType;
import org.openestate.io.daft_ie.xml.OverseasRentalAdType;
import org.openestate.io.daft_ie.xml.OverseasSaleAdType;
import org.openestate.io.daft_ie.xml.PropertyType;

public static void main( String[] args )
{
  // create a Daft object with some example data
  // this object corresponds to the <daft> root element in XML
  Daft daft = DaftIeUtils.getFactory().createDaft();

  // append some example objectss for rent to the Daft object
  daft.setOverseasRental( DaftIeUtils.getFactory().createDaftOverseasRental() );
  daft.getOverseasRental().getOverseasRentalAd().add( createAdForRent() );
  daft.getOverseasRental().getOverseasRentalAd().add( createAdForRent() );

  // append some example objectss for sale to the Daft object
  daft.setOverseasSales( DaftIeUtils.getFactory().createDaftOverseasSales() );
  daft.getOverseasSales().getOverseasSaleAd().add( createAdForSale() );
  daft.getOverseasSales().getOverseasSaleAd().add( createAdForSale() );
  daft.getOverseasSales().getOverseasSaleAd().add( createAdForSale() );

  // now make something useful with the object
}

protected static OverseasRentalAdType createAdForRent()
{
  // create an example real estate for rent
  OverseasRentalAdType ad = DaftIeUtils.getFactory().createOverseasRentalAdType();
  ad.setAddress( "Beispielstraße 123");
  ad.setAgentId( "123" );
  ad.setArea( "Berlin" );
  ad.setAvailableFrom( Calendar.getInstance() );
  ad.setBathroomNumber( RandomUtils.nextInt( 0, 5 ) );
  ad.setBedroomNumber( RandomUtils.nextInt( 0, 5 ) );
  ad.setCableTelevision( RandomUtils.nextInt( 0, 2 )==1 );
  ad.setCcEmail( "test@openestate.org" );
  ad.setCommercialType( CommercialType.LAND );
  ad.setContactName( "Max Mustermann" );
  ad.setCountry( "DE" );
  ad.setDescription( "A description about the property." );
  ad.setDishwasher( RandomUtils.nextInt( 0, 2 )==1 );
  ad.setDoubleBeds( RandomUtils.nextInt( 0, 5 ) );
  ad.setDryer( RandomUtils.nextInt( 0, 2 )==1 );
  ad.setExternalId( String.valueOf( RandomUtils.nextInt( 1, 1000 ) ) );
  ad.setFurnished( OverseasRentalAdType.Furnished.FURNISHED );
  ad.setHouseType( HouseType.TOWNHOUSE );
  ad.setLease( RandomUtils.nextInt( 100, 1000 ) );
  ad.setMainEmail( "test@openstate.org" );
  ad.setMicrowave( RandomUtils.nextInt( 0, 2 )==1 );
  ad.setNumberPeople( RandomUtils.nextInt( 0, 5 ) );
  ad.setPhone1( "030/123456" );
  ad.setPhone2( "030/123457" );
  ad.setPhoneInfo( "Some information about contacts via phone." );
  ad.setPropertyType( PropertyType.HOUSE );
  ad.setRegion( "Berlin" );
  ad.setRent( RandomUtils.nextInt( 100, 1000 ) );
  ad.setRentCollectionPeriod( OverseasRentalAdType.RentPeriod.MONTHLY );
  ad.setSingleBeds( RandomUtils.nextInt( 0, 5 ) );
  ad.setTwinBeds( RandomUtils.nextInt( 0, 5 ) );
  ad.setWashingMachine( RandomUtils.nextInt( 0, 2 )==1 );

  // add some features
  ad.setFeatures( DaftIeUtils.getFactory().createFeaturesType() );
  ad.getFeatures().getFeature().add( "another feature" );
  ad.getFeatures().getFeature().add( "some more feature" );

  // add some photos
  ad.setPhotos( DaftIeUtils.getFactory().createPhotosType() );
  try
  {
    ad.getPhotos().getPhoto().add( new URL( "http://www.mywebsite.org/image1.jpg" ) );
    ad.getPhotos().getPhoto().add( new URL( "http://www.mywebsite.org/image2.jpg" ) );
    ad.getPhotos().getPhoto().add( new URL( "http://www.mywebsite.org/image3.jpg" ) );
  }
  catch (MalformedURLException ex)
  {
  }

  return ad;
}

protected static OverseasSaleAdType createAdForSale()
{
  // create an example real estate for sale
  OverseasSaleAdType ad = DaftIeUtils.getFactory().createOverseasSaleAdType();
  ad.setAcres( RandomUtils.nextDouble( 10, 1000 ) );
  ad.setAddress( "Beispielstraße 123");
  ad.setAgentId( "123" );
  ad.setArea( "Berlin" );
  ad.setBathroomNumber( RandomUtils.nextInt( 0, 5 ) );
  ad.setBedroomNumber( RandomUtils.nextInt( 0, 5 ) );
  ad.setCcEmail( "test@openestate.org" );
  ad.setCo2Rating( "some notes about CO2 rating" );
  ad.setCommercialType( CommercialType.SHOP );
  ad.setContactName( "Max Mustermann" );
  ad.setCountry( "DE" );
  ad.setDescription( "A description about the property." );
  ad.setDirections( "some notes about directions" );
  ad.setEnergyRating( "some notes about energy rating" );
  ad.setExternalId( String.valueOf( RandomUtils.nextInt( 1, 1000 ) ) );
  ad.setHouseType( HouseType.DETACHED );
  ad.setIsNewDevelopment( RandomUtils.nextInt( 0, 2 )==1 );
  ad.setMainEmail( "test@openstate.org" );
  ad.setNewDevelopmentAvailability( "some notes about development" );
  ad.setPhone1( "030/123456" );
  ad.setPhone2( "030/123457" );
  ad.setPhoneInfo( "Some information about contacts via phone." );
  ad.setPrice( RandomUtils.nextInt( 100, 1000000 ) );
  ad.setPriceType( OverseasSaleAdType.PriceType.REGION );
  ad.setPropertyStatus( OverseasSaleAdType.PropertyStatus.FOR_SALE );
  ad.setPropertyType( PropertyType.HOUSE );
  ad.setRegion( "Berlin" );
  ad.setSquareMetres( RandomUtils.nextDouble( 10, 1000 ) );
  ad.setUnitsAvailable( RandomUtils.nextInt( 1, 50 ) );
  ad.setViewingDetails( "some notes about viewing details" );

  // add some features
  ad.setFeatures( DaftIeUtils.getFactory().createFeaturesType() );
  ad.getFeatures().getFeature().add( "another feature" );
  ad.getFeatures().getFeature().add( "some more feature" );

  // add some pdf documents
  ad.setPdfs( DaftIeUtils.getFactory().createPdfsType() );
  try
  {
    ad.getPdfs().getPdf().add( new URL( "http://www.mywebsite.org/document1.pdf" ) );
    ad.getPdfs().getPdf().add( new URL( "http://www.mywebsite.org/document2.pdf" ) );
  }
  catch (MalformedURLException ex)
  {
  }

  // add some photos
  ad.setPhotos( DaftIeUtils.getFactory().createPhotosType() );
  try
  {
    ad.getPhotos().getPhoto().add( new URL( "http://www.mywebsite.org/image1.jpg" ) );
    ad.getPhotos().getPhoto().add( new URL( "http://www.mywebsite.org/image2.jpg" ) );
    ad.getPhotos().getPhoto().add( new URL( "http://www.mywebsite.org/image3.jpg" ) );
  }
  catch (MalformedURLException ex)
  {
  }

  return ad;
}
```

See a full example at [`DaftIeWritingExample.java`](https://github.com/OpenEstate/OpenEstate-IO/blob/develop/Examples/src/main/java/org/openestate/io/examples/DaftIeWritingExample.java).


Writing XML in *daft.ie* format
-------------------------------

After a `org.openestate.io.daft_ie.xml.Daft` object was created, it can be
converted into a `org.openestate.io.daft_ie.DaftIeDocument` with the static
`newDocument()` function.

The class `org.openestate.io.daft_ie.DaftIeDocument` provides a `toXml()`
function, that finally writes the contents of the `Daft` object as XML into a
`java.io.File`, `java.io.OutputStream` or `java.io.Writer`.

```java
import java.io.File;
import org.openestate.io.daft_ie.DaftIeDocument;
import org.openestate.io.daft_ie.xml.Daft;

protected static void write( Daft daft, File file )
{
  try
  {
    DaftIeDocument doc = DaftIeDocument.newDocument( daft );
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

See a full example at [`DaftIeWritingExample.java`](https://github.com/OpenEstate/OpenEstate-IO/blob/develop/Examples/src/main/java/org/openestate/io/examples/DaftIeWritingExample.java).

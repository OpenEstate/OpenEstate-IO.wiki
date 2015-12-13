How to use *ImmoXML* format
===========================


Reading XML in *ImmoXML* format
-------------------------------

The class `org.openestate.io.immoxml.ImmoXmlUtils` provides a static
`createDocument()` function to read XML data in *ImmoXML* format from a
`java.io.File`, `java.io.InputStream`, `java.lang.String` or
`org.w3c.dom.Document` into a `org.openestate.io.immoxml.ImmoXmlDocument`.

```java
import java.io.File;
import org.apache.commons.lang3.StringUtils;
import org.openestate.io.immoxml.ImmoXmlDocument;
import org.openestate.io.immoxml.ImmoXmlUtils;
import org.openestate.io.immoxml.xml.Immoxml;

public static void main( String[] args )
{
  if (args.length<1)
  {
    System.err.println( "No file was specified!" );
    System.exit( 1 );
  }

  // read file into a ImmoXmlDocument
  ImmoXmlDocument doc = ImmoXmlUtils.createDocument( new File( args[0] ) );

  // convert ImmoXmlDocument into a Java object
  Immoxml immoxml = doc.toObject();

  // now we can access the XML content through ordinary Java objects
  for (Anbieter anbieter : immoxml.getAnbieter())
  {
    System.out.println( "found agency '" + anbieter.getAnbieternr() + "'" );

    // process real estates of the agency
    for (Immobilie immobilie : anbieter.getImmobilie())
    {
      // get object nr
      String objectNr = (immobilie.getVerwaltungTechn()!=null)?
        immobilie.getVerwaltungTechn().getObjektnrIntern(): "???";

      // get object title
      String objectTitle = (immobilie.getFreitexte()!=null)?
        immobilie.getFreitexte().getObjekttitel(): "???";

      // print object informations to console
      System.out.println( "> found object '" + objectNr + "' "
        + "with title '" + objectTitle + "'" );
    }
  }
}
```

See a full example at [`ImmoXmlReadingExample.java`](https://github.com/OpenEstate/OpenEstate-IO/blob/develop/Examples/src/main/java/org/openestate/io/examples/ImmoXmlReadingExample.java).


Accessing XML data in *ImmoXML* format
--------------------------------------

The class `org.openestate.io.immoxml.xml.Immoxml` is equivalent to a `<immoxml>`
root element in a *ImmoXML* document. For example the following code creates a
*ImmoXML* document programmatically:

```java
import java.util.Calendar;
import java.util.Currency;
import org.apache.commons.lang3.RandomStringUtils;
import org.apache.commons.lang3.RandomUtils;
import org.apache.commons.lang3.StringUtils;
import org.openestate.io.immoxml.ImmoXmlUtils;
import org.openestate.io.immoxml.ImmoXmlDocument;
import org.openestate.io.immoxml.xml.Aktion;
import org.openestate.io.immoxml.xml.Anbieter;
import org.openestate.io.immoxml.xml.Haus;
import org.openestate.io.immoxml.xml.Immobilie;
import org.openestate.io.immoxml.xml.Immoxml;
import org.openestate.io.immoxml.xml.Uebertragung;

public static void main( String[] args )
{
  // create an Immoxml object with some example data
  // this object corresponds to the <immoxml> root element in XML
  Immoxml immoxml = ImmoXmlUtils.getFactory().createImmoxml();
  immoxml.setUebertragung( createUebertragung() );
  immoxml.getAnbieter().add( createAnbieter() );

  // now make something useful with the object
}

protected static Uebertragung createUebertragung()
{
  // create an example transfer
  Uebertragung uebertragung = ImmoXmlUtils.getFactory().createUebertragung();
  uebertragung.setArt( Uebertragung.Art.OFFLINE );
  uebertragung.setSendersoftware( "OpenEstate.org" );
  uebertragung.setTechnEmail( "info@openestate.org" );
  uebertragung.setUmfang( Uebertragung.Umfang.VOLL );
  return uebertragung;
}

protected static Anbieter createAnbieter()
{
  // create an example agency
  Anbieter anbieter = ImmoXmlUtils.getFactory().createAnbieter();
  anbieter.setAnbieternr( "123456" );
  anbieter.setFirma( "Agency Name" );
  anbieter.setImmoxmlAnid( "123456");

  // add some real estates to the agency
  anbieter.getImmobilie().add( createImmobilie() );
  anbieter.getImmobilie().add( createImmobilie() );

  return anbieter;
}

protected static Immobilie createImmobilie()
{
  // create an example real estate
  Immobilie immobilie = ImmoXmlUtils.getFactory().createImmobilie();

  // add some administrative informations
  immobilie.setVerwaltungTechn( ImmoXmlUtils.getFactory().createVerwaltungTechn() );
  immobilie.getVerwaltungTechn().setAktion( ImmoXmlUtils.getFactory().createAktion() );
  immobilie.getVerwaltungTechn().getAktion().setAktionart( Aktion.AktionArt.CHANGE );
  immobilie.getVerwaltungTechn().setObjektnrIntern( RandomStringUtils.randomNumeric( 10 ) );

  // set categorization
  immobilie.setObjektkategorie( ImmoXmlUtils.getFactory().createObjektkategorie() );
  immobilie.getObjektkategorie().setNutzungsart( ImmoXmlUtils.getFactory().createNutzungsart() );
  immobilie.getObjektkategorie().getNutzungsart().setANLAGE( RandomUtils.nextInt( 0, 2 )==1 );
  immobilie.getObjektkategorie().getNutzungsart().setGEWERBE( RandomUtils.nextInt( 0, 2 )==1 );
  immobilie.getObjektkategorie().getNutzungsart().setWAZ( RandomUtils.nextInt( 0, 2 )==1 );
  immobilie.getObjektkategorie().getNutzungsart().setWOHNEN( RandomUtils.nextInt( 0, 2 )==1 );
  immobilie.getObjektkategorie().setVermarktungsart( ImmoXmlUtils.getFactory().createVermarktungsart() );
  immobilie.getObjektkategorie().getVermarktungsart().setKAUF( true );
  immobilie.getObjektkategorie().setObjektart( ImmoXmlUtils.getFactory().createObjektart() );

  Haus singleFamilyHouse = ImmoXmlUtils.getFactory().createHaus();
  singleFamilyHouse.setHaustyp( Haus.Haustyp.EINFAMILIENHAUS );
  immobilie.getObjektkategorie().getObjektart().getHaus().add( singleFamilyHouse );

  // add some informations about the location
  immobilie.setGeo( ImmoXmlUtils.getFactory().createGeo() );
  immobilie.getGeo().setPlz( RandomStringUtils.randomNumeric( 5 ) );
  immobilie.getGeo().setOrt( "Berlin" );
  immobilie.getGeo().setLand( ImmoXmlUtils.getFactory().createLand() );
  immobilie.getGeo().getLand().setIsoLand( Locale.GERMANY.getISO3Country() );

  // add some informations about prices
  immobilie.setPreise( ImmoXmlUtils.getFactory().createPreise() );
  immobilie.getPreise().setHeizkosten( 456.0 );
  immobilie.getPreise().setKaufpreis( 123456.79 );

  // add some informations about features
  immobilie.setAusstattung( ImmoXmlUtils.getFactory().createAusstattung() );
  immobilie.getAusstattung().setGartennutzung( true );
  immobilie.getAusstattung().setHeizungsart( ImmoXmlUtils.getFactory().createHeizungsart() );
  immobilie.getAusstattung().getHeizungsart().setZENTRAL( true );
  immobilie.getAusstattung().getHeizungsart().setFUSSBODEN( true );

  // add some descriptions
  immobilie.setFreitexte( ImmoXmlUtils.getFactory().createFreitexte() );
  immobilie.getFreitexte().setObjekttitel( "A title for the property." );
  immobilie.getFreitexte().setObjektbeschreibung( "Some longer descriptive text about the property." );

  // set the contact person
  immobilie.setKontaktperson( ImmoXmlUtils.getFactory().createKontaktperson() );
  immobilie.getKontaktperson().setName( "Max Mustermann" );
  immobilie.getKontaktperson().setEmailDirekt( "max@mustermann.org" );
  immobilie.getKontaktperson().setTelDurchw( "030/123456789" );
  immobilie.getKontaktperson().setPlz( RandomStringUtils.randomNumeric( 5 ) );
  immobilie.getKontaktperson().setOrt( "Berlin" );
  immobilie.getKontaktperson().setLand( ImmoXmlUtils.getFactory().createLand() );
  immobilie.getKontaktperson().getLand().setIsoLand( Locale.GERMANY.getISO3Country() );

  return immobilie;
}
```

See a full example at [`ImmoXmlWritingExample.java`](https://github.com/OpenEstate/OpenEstate-IO/blob/develop/Examples/src/main/java/org/openestate/io/examples/ImmoXmlWritingExample.java).


Writing XML in *ImmoXML* format
-------------------------------

After a `org.openestate.io.immoxml.xml.Immoxml` object was created, it can
be converted into a `org.openestate.io.immoxml.ImmoXmlDocument` with the static
`newDocument()` function.

The class `org.openestate.io.immoxml.ImmoXmlDocument` provides a `toXml()`
function, that finally writes the contents of the `Immoxml` object as XML into a
`java.io.File`, `java.io.OutputStream` or `java.io.Writer`.

```java
import java.io.File;
import org.openestate.io.immoxml.ImmoXmlDocument;
import org.openestate.io.immoxml.xml.Immoxml;

protected static void write( Immoxml immoxml, File file )
{
  try
  {
    ImmoXmlDocument doc = ImmoXmlDocument.newDocument( immoxml );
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

See a full example at [`ImmoXmlWritingExample.java`](https://github.com/OpenEstate/OpenEstate-IO/blob/develop/Examples/src/main/java/org/openestate/io/examples/ImmoXmlWritingExample.java).

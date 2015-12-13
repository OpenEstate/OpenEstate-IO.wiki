How to use *OpenImmo* format
============================


Document types in *OpenImmo* format
-----------------------------------

*OpenImmo* specifies two types of XML documents:

1.  A document with a `<openimmo>` root element contains real estate data, that
    is for example transferred between an agency and a real estate portal. This
    type of document is represented by the
    `org.openestate.io.openimmo.OpenImmoTransferDocument` class.

2.  A document with a `<openimmo_feedback>` root element contains data of a
    contact request by a customer. Those files are sent from a real estate
    portal to the agency. This type of document is represented by the
    `org.openestate.io.openimmo.OpenImmoFeedbackDocument` class.

Both document classes are extending the general / abstract
`org.openestate.io.openimmo.OpenImmoDocument` class.


Reading XML in *OpenImmo* format
--------------------------------

The class `org.openestate.io.openimmo.OpenImmoUtils` provides a static
`createDocument()` function to read XML data in *OpenImmo* format from a
`java.io.File`, `java.io.InputStream`, `java.lang.String` or
`org.w3c.dom.Document` into a
`org.openestate.io.openimmo.OpenImmoDocument`.

The `createDocument()` function returns either a
`org.openestate.io.openimmo.OpenImmoTransferDocument` or a
`org.openestate.io.openimmo.OpenImmoFeedbackDocument` - depending on the type of
*OpenImmo* document.

```java
import java.io.File;
import org.apache.commons.lang3.StringUtils;
import org.openestate.io.openimmo.OpenImmoTransferDocument;
import org.openestate.io.openimmo.OpenImmoUtils;
import org.openestate.io.openimmo.xml.Anbieter;
import org.openestate.io.openimmo.xml.Immobilie;
import org.openestate.io.openimmo.xml.Objekt;
import org.openestate.io.openimmo.xml.Openimmo;
import org.openestate.io.openimmo.xml.OpenimmoFeedback;

public static void main( String[] args )
{
  if (args.length<1)
  {
    System.err.println( "No file was specified!" );
    System.exit( 1 );
  }

  // read file into a OpenImmoTransferDocument
  OpenImmoTransferDocument doc = (OpenImmoTransferDocument)
    OpenImmoUtils.createDocument( new File( args[0] ) );

  // convert OpenImmoTransferDocument into a Java object
  Openimmo openimmo = doc.toObject();

  // now we can access the XML content through ordinary Java objects
  for (Anbieter anbieter : openimmo.getAnbieter())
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

See a full example at [`OpenImmoReadingExample.java`](https://github.com/OpenEstate/OpenEstate-IO/blob/develop/Examples/src/main/java/org/openestate/io/examples/OpenImmoReadingExample.java).


Accessing XML data in *OpenImmo* format
---------------------------------------

The class `org.openestate.io.openimmo.xml.Openimmo` is equivalent to a
`<openimmo>` root element in a *OpenImmo* document. For example the following
code creates a *OpenImmo* document programmatically:

```java
import java.util.Calendar;
import java.util.Locale;
import org.apache.commons.lang3.RandomStringUtils;
import org.apache.commons.lang3.RandomUtils;
import org.apache.commons.lang3.StringUtils;
import org.openestate.io.openimmo.OpenImmoTransferDocument;
import org.openestate.io.openimmo.OpenImmoUtils;
import org.openestate.io.openimmo.OpenImmoVersion;
import org.openestate.io.openimmo.xml.Aktion;
import org.openestate.io.openimmo.xml.Anbieter;
import org.openestate.io.openimmo.xml.Haus;
import org.openestate.io.openimmo.xml.Immobilie;
import org.openestate.io.openimmo.xml.Openimmo;
import org.openestate.io.openimmo.xml.Uebertragung;

public static void main( String[] args )
{
  // create an Openimmo object with some example data
  // this object corresponds to the <openimmo> root element in XML
  Openimmo openimmo = OpenImmoUtils.getFactory().createOpenimmo();
  openimmo.setUebertragung( createUebertragung() );
  openimmo.getAnbieter().add( createAnbieter() );

  // now make something useful with the object
}

protected static Uebertragung createUebertragung()
{
  // create an example transfer
  Uebertragung uebertragung = OpenImmoUtils.getFactory().createUebertragung();
  uebertragung.setArt( Uebertragung.Art.OFFLINE );
  uebertragung.setModus( Uebertragung.Modus.NEW );
  uebertragung.setSendersoftware( "OpenEstate.org" );
  uebertragung.setSenderversion( "1.1-SNAPSHOT" );
  uebertragung.setTechnEmail( "info@openestate.org" );
  uebertragung.setTimestamp( Calendar.getInstance() );
  uebertragung.setUmfang( Uebertragung.Umfang.VOLL );
  return uebertragung;
}

protected static Anbieter createAnbieter()
{
  // create an example agency
  Anbieter anbieter = OpenImmoUtils.getFactory().createAnbieter();
  anbieter.setAnbieternr( "123456" );
  anbieter.setFirma( "Agency Name" );
  anbieter.setOpenimmoAnid( "123456");

  // add some real estates to the agency
  anbieter.getImmobilie().add( createImmobilie() );
  anbieter.getImmobilie().add( createImmobilie() );

  return anbieter;
}

protected static Immobilie createImmobilie()
{
  // create an example real estate
  Immobilie immobilie = OpenImmoUtils.getFactory().createImmobilie();

  // add some administrative informations
  immobilie.setVerwaltungTechn( OpenImmoUtils.getFactory().createVerwaltungTechn() );
  immobilie.getVerwaltungTechn().setAktion( OpenImmoUtils.getFactory().createAktion() );
  immobilie.getVerwaltungTechn().getAktion().setAktionart( Aktion.AktionArt.CHANGE );
  immobilie.getVerwaltungTechn().setObjektnrIntern( RandomStringUtils.randomNumeric( 10 ) );

  // set categorization
  immobilie.setObjektkategorie( OpenImmoUtils.getFactory().createObjektkategorie() );
  immobilie.getObjektkategorie().setNutzungsart( OpenImmoUtils.getFactory().createNutzungsart() );
  immobilie.getObjektkategorie().getNutzungsart().setANLAGE( RandomUtils.nextInt( 0, 2 )==1 );
  immobilie.getObjektkategorie().getNutzungsart().setGEWERBE( RandomUtils.nextInt( 0, 2 )==1 );
  immobilie.getObjektkategorie().getNutzungsart().setWAZ( RandomUtils.nextInt( 0, 2 )==1 );
  immobilie.getObjektkategorie().getNutzungsart().setWOHNEN( RandomUtils.nextInt( 0, 2 )==1 );
  immobilie.getObjektkategorie().setVermarktungsart( OpenImmoUtils.getFactory().createVermarktungsart() );
  immobilie.getObjektkategorie().getVermarktungsart().setKAUF( true );
  immobilie.getObjektkategorie().setObjektart( OpenImmoUtils.getFactory().createObjektart() );

  Haus singleFamilyHouse = OpenImmoUtils.getFactory().createHaus();
  singleFamilyHouse.setHaustyp( Haus.Haustyp.EINFAMILIENHAUS );
  immobilie.getObjektkategorie().getObjektart().getHaus().add( singleFamilyHouse );

  // add some informations about the location
  immobilie.setGeo( OpenImmoUtils.getFactory().createGeo() );
  immobilie.getGeo().setPlz( RandomStringUtils.randomNumeric( 5 ) );
  immobilie.getGeo().setOrt( "Berlin" );
  immobilie.getGeo().setLand( OpenImmoUtils.getFactory().createLand() );
  immobilie.getGeo().getLand().setIsoLand( Locale.GERMANY.getISO3Country() );

  // add some informations about prices
  immobilie.setPreise( OpenImmoUtils.getFactory().createPreise() );
  immobilie.getPreise().setHeizkosten( 456.0 );
  immobilie.getPreise().setKaufpreis( OpenImmoUtils.getFactory().createKaufpreis() );
  immobilie.getPreise().getKaufpreis().setAufAnfrage( false );
  immobilie.getPreise().getKaufpreis().setValue( 123456.79 );

  // add some informations about features
  immobilie.setAusstattung( OpenImmoUtils.getFactory().createAusstattung() );
  immobilie.getAusstattung().setGaestewc( true );
  immobilie.getAusstattung().setGartennutzung( true );
  immobilie.getAusstattung().setHeizungsart( OpenImmoUtils.getFactory().createHeizungsart() );
  immobilie.getAusstattung().getHeizungsart().setZENTRAL( true );
  immobilie.getAusstattung().getHeizungsart().setFUSSBODEN( true );

  // add some descriptions
  immobilie.setFreitexte( OpenImmoUtils.getFactory().createFreitexte() );
  immobilie.getFreitexte().setObjekttitel( "A title for the property." );
  immobilie.getFreitexte().setObjektbeschreibung( "Some longer descriptive text about the property." );

  // set the contact person
  immobilie.setKontaktperson( OpenImmoUtils.getFactory().createKontaktperson() );
  immobilie.getKontaktperson().setName( "Max Mustermann" );
  immobilie.getKontaktperson().setEmailFeedback( "max@mustermann.org" );
  immobilie.getKontaktperson().setTelDurchw( "030/123456789" );
  immobilie.getKontaktperson().setPlz( RandomStringUtils.randomNumeric( 5 ) );
  immobilie.getKontaktperson().setOrt( "Berlin" );
  immobilie.getKontaktperson().setLand( OpenImmoUtils.getFactory().createLand() );
  immobilie.getKontaktperson().getLand().setIsoLand( Locale.GERMANY.getISO3Country() );

  return immobilie;
}
```

See a full example at [`OpenImmoWritingExample.java`](https://github.com/OpenEstate/OpenEstate-IO/blob/develop/Examples/src/main/java/org/openestate/io/examples/OpenImmoWritingExample.java).


Writing XML in *OpenImmo* format
--------------------------------

After a `org.openestate.io.openimmo.xml.Openimmo` object was created, it can be
converted into a `org.openestate.io.openimmo.OpenImmoTransferDocument` with the
static `newDocument()` function.

The class `org.openestate.io.openimmo.OpenImmoTransferDocument` provides a
`toXml()` function, that finally writes the contents of the `Openimmo` object as
XML into a `java.io.File`, `java.io.OutputStream` or `java.io.Writer`.

```java
import java.io.File;
import org.openestate.io.openimmo.OpenImmoTransferDocument;
import org.openestate.io.openimmo.xml.Openimmo;

protected static void write( Openimmo openimmo, File file )
{
  try
  {
    OpenImmoTransferDocument doc = OpenImmoTransferDocument.newDocument( openimmo );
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

See a full example at [`OpenImmoWritingExample.java`](https://github.com/OpenEstate/OpenEstate-IO/blob/develop/Examples/src/main/java/org/openestate/io/examples/OpenImmoWritingExample.java).


Migrating between different *OpenImmo* versions
-----------------------------------------------

*OpenEstate-IO-OpenImmo* supports all versions of the *OpenImmo* format, that
were ever released to public. The Java classes in the
`org.openestate.io.openimmo.xml` package are bound to version 1.2.7 of the
*OpenImmo* format.

If a document in *OpenImmo* format is imported in any desired version, a call to
the `toObject()` function will **automatically update** the document to the
latest version 1.2.7 before the Java object is created.

In order to write a *OpenImmo* document with an earlier version then 1.2.7, you
can call the `downgrade()` function on the document before calling the `toXml()`
function:

```java
import java.io.File;
import org.openestate.io.openimmo.OpenImmoTransferDocument;
import org.openestate.io.openimmo.OpenImmoVersion;
import org.openestate.io.openimmo.xml.Openimmo;

protected static void write( Openimmo openimmo, File file, OpenImmoVersion version )
{
  try
  {
    OpenImmoTransferDocument doc = OpenImmoTransferDocument.newDocument( openimmo );
    doc.downgrade( version );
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

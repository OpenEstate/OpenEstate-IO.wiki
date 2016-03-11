How to use *wohnen-in-suedtirol.it* format
==========================================


Reading XML in *wohnen-in-suedtirol.it* format
----------------------------------------------

The class `org.openestate.io.wis_it.WisItUtils` provides a static
`createDocument()` function to read XML data in *wohnen-in-suedtirol.it* format from a
`java.io.File`, `java.io.InputStream`, `java.lang.String` or
`org.w3c.dom.Document` into a `org.openestate.io.wis_it.WisItDocument`.

```java
import java.io.File;
import org.apache.commons.lang3.StringUtils;
import org.openestate.io.wis_it.WisItDocument;
import org.openestate.io.wis_it.WisItUtils;
import org.openestate.io.wis_it.xml.ObjectType;
import org.openestate.io.wis_it.xml.WIS;

public static void main( String[] args )
{
  if (args.length<1)
  {
    System.err.println( "No file was specified!" );
    System.exit( 1 );
  }

  // read file into a WisItDocument
  WisItDocument doc = WisItUtils.createDocument( new File( args[0] ) );

  // convert WisItDocument into a Java object
  WIS wis = doc.toObject();

  // now we can access the XML content through ordinary Java objects
  if (wis.getOBJEKTE()!=null)
  {
    for (ObjectType obj : wis.getOBJEKTE().getOBJEKT())
    {
      // get object nr
      String objectNr = StringUtils.trimToNull( obj.getID() );
      if (objectNr==null) objectNr = "???";

      // get object description
      String objectInfo = StringUtils.trimToNull( obj.getINFODE() );
      if (objectInfo==null) objectInfo = obj.getINFOIT();
      if (objectInfo==null) objectInfo = "???";

      // print object informations to console
      System.out.println( "> found object '" + objectNr + "' "
        + "with title '" + objectInfo + "'" );
    }
  }
}
```

See a full example at [`WisItReadingExample.java`](https://github.com/OpenEstate/OpenEstate-IO/blob/develop/Examples/src/main/java/org/openestate/io/examples/WisItReadingExample.java).


Accessing XML data in *wohnen-in-suedtirol.it* format
-----------------------------------------------------

The class `org.openestate.io.wis_it.xml.WIS` is equivalent to a `<WIS>` root
element in a *wohnen-in-suedtirol.it* document. For example the following code
creates a *wohnen-in-suedtirol.it* document programmatically:

```java
import java.util.Calendar;
import org.apache.commons.lang3.RandomStringUtils;
import org.apache.commons.lang3.RandomUtils;
import org.apache.commons.lang3.StringUtils;
import org.openestate.io.wis_it.WisItDocument;
import org.openestate.io.wis_it.WisItUtils;
import org.openestate.io.wis_it.xml.AreaType;
import org.openestate.io.wis_it.xml.ConditionType;
import org.openestate.io.wis_it.xml.EnergyStandard;
import org.openestate.io.wis_it.xml.HeatingType;
import org.openestate.io.wis_it.xml.MarketingType;
import org.openestate.io.wis_it.xml.ObjectType;
import org.openestate.io.wis_it.xml.PropertyType;
import org.openestate.io.wis_it.xml.WIS;

public static void main( String[] args )
{
  // create a WIS object with some example data
  // this object corresponds to the <WIS> element in XML
  WIS wis = WisItUtils.getFactory().createWIS();
  wis.setBENUTZER( WisItUtils.getFactory().createWISBENUTZER() );
  wis.setOBJEKTE( WisItUtils.getFactory().createWISOBJEKTE() );

  // append some example ads to the transfer
  wis.getOBJEKTE().getOBJEKT().add( createOBJEKT() );
  wis.getOBJEKTE().getOBJEKT().add( createOBJEKT() );
  wis.getOBJEKTE().getOBJEKT().add( createOBJEKT() );

  // now make something useful with the object
}

protected static ObjectType createOBJEKT()
{
  // create an example real estate
  ObjectType obj = WisItUtils.getFactory().createObjectType();
  obj.setABSTELLPLATZ( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setAUFANFRAGE( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setAUFZUG( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setBALKON( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setBAUJAHR( String.valueOf( RandomUtils.nextInt( 1900, 2015 ) ) );
  obj.setDACHBODEN( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setFLAECHEART( AreaType.NETTO );
  obj.setFOERDERBAR( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setFRAKTION( "some notes about the fraction" );
  obj.setGARAGE( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setGRUENFLAECHE( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setGUELTIGBIS( Calendar.getInstance() );
  obj.setHEIZUNG( HeatingType.ZENTRAL );
  obj.setID( RandomStringUtils.randomAlphanumeric( 5 ) );
  obj.setIMMOBILIENART( PropertyType.EINFAMILIENHAUS );
  obj.setINFODE( "some description in german language" );
  obj.setINFOIT( "some description in italian language" );
  obj.setKELLER( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setKLIMAHAUS( EnergyStandard.A );
  obj.setKONVENTIONIERT( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setKUBATUR( RandomUtils.nextDouble( 100, 1000 ) );
  obj.setLOESCHEN( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setLOGGIA( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setMIETEKAUF( MarketingType.MIETE );
  obj.setNUTZFLAECHE( RandomUtils.nextDouble( 100, 1000 ) );
  obj.setORT( "Bozen" );
  obj.setPREIS( RandomUtils.nextDouble( 300, 3000 ) );
  obj.setSTOCKWERK( RandomUtils.nextInt( 0, 5 ) );
  obj.setSTOCKWERKE( RandomUtils.nextInt( 0, 10 ) );
  obj.setTERRASSE( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setUEBERGABEZEITPUNKT( "some notes about the time of handover" );
  obj.setZIMMER( RandomUtils.nextInt( 1, 5 ) );
  obj.setZUSTAND( ConditionType.GEBRAUCHT );

  obj.setBILD1( obj.getID() + "_1.jpg" );
  obj.setBILD2( obj.getID() + "_2.jpg" );
  obj.setBILD3( obj.getID() + "_3.jpg" );
  obj.setBILD4( obj.getID() + "_4.jpg" );
  obj.setBILD5( obj.getID() + "_5.jpg" );
  obj.setBILD6( obj.getID() + "_6.jpg" );
  obj.setBILD7( obj.getID() + "_7.jpg" );
  obj.setBILD8( obj.getID() + "_8.jpg" );
  obj.setBILD9( obj.getID() + "_9.jpg" );
  obj.setBILD10( obj.getID() + "_10.jpg" );

  obj.setDOWNLOAD1( obj.getID() + "_1.pdf" );
  obj.setDOWNLOAD2( obj.getID() + "_2.pdf" );
  obj.setDOWNLOAD3( obj.getID() + "_3.pdf" );

  return obj;
}
```

See a full example at [`WisItWritingExample.java`](https://github.com/OpenEstate/OpenEstate-IO/blob/develop/Examples/src/main/java/org/openestate/io/examples/WisItWritingExample.java).


Writing XML in *wohnen-in-suedtirol.it* format
----------------------------------------------

After a `org.openestate.io.wis_it.xml.WIS` object was created, it can be
converted into a `org.openestate.io.wis_it.WisItDocument` with the static
`newDocument()` function.

The class `org.openestate.io.wis_it.WisItDocument` provides a `toXml()`
function, that finally writes the contents of the `WIS` object as XML into a
`java.io.File`, `java.io.OutputStream` or `java.io.Writer`.

```java
import java.io.File;
import org.openestate.io.wis_it.WisItDocument;
import org.openestate.io.wis_it.xml.WIS;

protected static void write( WIS wis, File file )
{
  try
  {
    WisItDocument doc = WisItDocument.newDocument( wis );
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

See a full example at [`WisItWritingExample.java`](https://github.com/OpenEstate/OpenEstate-IO/blob/develop/Examples/src/main/java/org/openestate/io/examples/WisItWritingExample.java).

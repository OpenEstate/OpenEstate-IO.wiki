How to use *IS24-CSV* format
============================


Reading CSV in *IS24-CSV* format
--------------------------------

The class `org.openestate.io.is24_csv.Is24CsvParser` provides a static
`create()` function, that creates a CSV parser on a `java.io.File` or
`java.io.InputStream`. The parser creates a
`org.openestate.io.is24_csv.Is24CsvRecord` object for each line in the CSV
input.

```java
import java.io.File;
import java.io.InputStream;
import org.apache.commons.io.IOUtils;
import org.openestate.io.is24_csv.Is24CsvParser;
import org.openestate.io.is24_csv.Is24CsvRecord;

public static void main( String[] args )
{
  if (args.length<1)
  {
    System.err.println( "No file was specified!" );
    System.exit( 1 );
  }
  Is24CsvParser parser = null;
  try
  {
    parser = Is24CsvParser.create( new File( args[0] ) );

    // process records
    while (parser.hasNext())
    {
      Is24CsvRecord record = parser.next();

      // get object nr
      String objectNr = record.getAnbieterObjektId();
      if (objectNr==null) objectNr = "???";

      // get object title
      String objectTitle = record.getUeberschrift();
      if (objectTitle==null) objectTitle = "???";

      // print object informations to console
      System.out.println( "> found object '" + objectNr + "' "
        + "with title '" + objectTitle + "'" );
    }
  }
  finally
  {
    IOUtils.closeQuietly( parser );
  }
}

```

See a full example at [`Is24CsvReadingExample.java`](https://github.com/OpenEstate/OpenEstate-IO/blob/develop/Examples/src/main/java/org/openestate/io/examples/Is24CsvReadingExample.java).


Accessing CSV data in *IS24-CSV* format
---------------------------------------

The class `org.openestate.io.is24_csv.Is24CsvRecord` represents a general record
in a *IS24-CSV* file. *IS24-CSV* differentiates between different record types,
which are separately implemented in the `org.openestate.io.is24_csv.records`
package. Depending on the real estate type, a different record is used.

For example the following code creates some *IS24-CSV* records programmatically:

```java
import java.util.ArrayList;
import java.util.Currency;
import java.util.List;
import org.apache.commons.lang3.RandomStringUtils;
import org.apache.commons.lang3.RandomUtils;
import org.apache.commons.lang3.StringUtils;
import org.apache.commons.lang3.SystemUtils;
import org.openestate.io.is24_csv.Is24CsvPrinter;
import org.openestate.io.is24_csv.Is24CsvRecord;
import org.openestate.io.is24_csv.records.HausKauf;
import org.openestate.io.is24_csv.records.WohnungMiete;
import org.openestate.io.is24_csv.types.Ausstattung;
import org.openestate.io.is24_csv.types.Auswahl;
import org.openestate.io.is24_csv.types.Bauphase;
import org.openestate.io.is24_csv.types.Befeuerungsart;
import org.openestate.io.is24_csv.types.Datei;
import org.openestate.io.is24_csv.types.DateiSuffix;
import org.openestate.io.is24_csv.types.DateiTyp;
import org.openestate.io.is24_csv.types.EnergieausweisTyp;
import org.openestate.io.is24_csv.types.Heizungsart;
import org.openestate.io.is24_csv.types.Importmodus;
import org.openestate.io.is24_csv.types.ObjektkategorieHaus;
import org.openestate.io.is24_csv.types.ObjektkategorieWohnung;
import org.openestate.io.is24_csv.types.Objektzustand;
import org.openestate.io.is24_csv.types.Stellplatz;

public static void main( String[] args )
{
  // create some CSV records
  List<Is24CsvRecord> records = new ArrayList<Is24CsvRecord>();
  records.add( createHausKaufRecord() );
  records.add( createHausKaufRecord() );
  records.add( createWohnungMieteRecord() );
  records.add( createWohnungMieteRecord() );

  // now make something useful with the records
}

protected static Is24CsvRecord createHausKaufRecord()
{
  // create an example real estate
  HausKauf obj = new HausKauf();
  init( obj );

  obj.setAnzahlBadezimmer( RandomUtils.nextInt( 1, 5 ) );
  obj.setAnzahlGarageStellplatz( RandomUtils.nextInt( 1, 5 ) );
  obj.setAnzahlSchlafzimmer( RandomUtils.nextInt( 1, 5 ) );
  obj.setAusstattung( Ausstattung.GEHOBEN );
  obj.setBarrierefrei( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setBaujahr( RandomUtils.nextInt( 1900, 1990 ) );
  obj.setBauphase( Bauphase.FERTIG_GESTELLT );
  obj.setBefeuerungsart( Befeuerungsart.KOHLE );
  obj.setDenkmalschutz( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setEinliegerwohnung( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setEnergieausweisInklWarmwasser( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setEnergieausweisKennwert( RandomUtils.nextDouble( 50, 500 ) );
  obj.setEnergieausweisTyp( EnergieausweisTyp.ENERGIEVERBRAUCHSKENNWERT );
  obj.setFerienhaus( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setGaesteWc( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setGrundstuecksflaeche( RandomUtils.nextDouble( 200, 2000 ) );
  obj.setHeizungsart( Heizungsart.ZENTRALHEIZUNG );
  obj.setKaufpreis( RandomUtils.nextDouble( 100000, 1000000 ) );
  obj.setKeller( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setMieteinnahmenProMonat( RandomUtils.nextDouble( 5000, 50000 ) );
  obj.setNutzflaeche( RandomUtils.nextDouble( 200, 1000 ) );
  obj.setObjektkategorie( ObjektkategorieHaus.MEHRFAMILIENHAUS );
  obj.setObjektzustand( Objektzustand.GEPFLEGT );
  obj.setSanierungsjahr( RandomUtils.nextInt( 1990, 2010 ) );
  obj.setStellplatz( Stellplatz.CARPORT );
  obj.setStellplatzpreis( RandomUtils.nextDouble( 1000, 5000 ) );
  obj.setVerfuegbarAb( "notes about availability" );
  obj.setVermietet( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setWohnflaeche( RandomUtils.nextDouble( 100, 500 ) );
  obj.setZimmer( RandomUtils.nextInt( 1, 10 ) );
  return obj;
}

protected static Is24CsvRecord createWohnungMieteRecord()
{
  // create an example real estate
  WohnungMiete obj = new WohnungMiete();
  init( obj );

  obj.setAnzahlBadezimmer( RandomUtils.nextInt( 1, 5 ) );
  obj.setAnzahlGarageStellplatz( RandomUtils.nextInt( 1, 5 ) );
  obj.setAnzahlSchlafzimmer( RandomUtils.nextInt( 1, 5 ) );
  obj.setAufzug( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setAusstattung( Ausstattung.GEHOBEN );
  obj.setBalkonTerrasse( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setBarrierefrei( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setBaujahr( RandomUtils.nextInt( 1900, 1990 ) );
  obj.setBefeuerungsart( Befeuerungsart.OEL );
  obj.setEinbaukueche( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setEnergieausweisInklWarmwasser( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setEnergieausweisKennwert( RandomUtils.nextDouble( 50, 500 ) );
  obj.setEnergieausweisTyp( EnergieausweisTyp.ENERGIEVERBRAUCHSKENNWERT );
  obj.setEtage( RandomUtils.nextInt( 0, 10 ) );
  obj.setEtagenzahl( RandomUtils.nextInt( 0, 10 ) );
  obj.setFoerderung( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setGaesteWc( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setGartennutzung( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setHaustiere( Auswahl.NACH_VEREINBARUNG );
  obj.setHeizkosten( RandomUtils.nextDouble( 100, 500 ) );
  obj.setHeizungsart( Heizungsart.OFENHEIZUNG );
  obj.setKaltmiete( RandomUtils.nextDouble( 500, 3000 ) );
  obj.setKaution( "notes about deposit" );
  obj.setKeller( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setNebenkosten( RandomUtils.nextDouble( 100, 500 ) );
  obj.setNebenkostenInklHeizkosten( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setNutzflaeche( RandomUtils.nextDouble( 50, 500 ) );
  obj.setObjektkategorie( ObjektkategorieWohnung.PENTHOUSE );
  obj.setObjektzustand( Objektzustand.MODERNISIERT );
  obj.setSanierungsjahr( RandomUtils.nextInt( 1990, 2010 ) );
  obj.setSeniorengerecht( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setStellplatz( Stellplatz.TIEFGARAGE );
  obj.setStellplatzmiete( RandomUtils.nextDouble( 50, 500 ) );
  obj.setVerfuegbarAb( "notes about availability" );
  obj.setWarmmiete( RandomUtils.nextDouble( 500, 2000 ) );
  obj.setWohnflaeche( RandomUtils.nextDouble( 50, 250 ) );
  obj.setZimmer( RandomUtils.nextInt( 1, 10 ) );
  return obj;
}

protected static void init( Is24CsvRecord obj )
{
  obj.setAdressdruck( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setAktiv( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setAnbieterObjektId( RandomStringUtils.randomAlphanumeric( 5 ) );
  obj.setBeschreibungAusstattung( "description about features" );
  obj.setBeschreibungLage( "description about location" );
  obj.setBeschreibungObjekt( "description about object" );
  obj.setBeschreibungSonstiges( "further descriptions" );
  obj.setGruppierungId( RandomUtils.nextInt( 0, 1000 ) );
  obj.setImportmodus( Importmodus.IMPORTIEREN );
  obj.setInternationaleRegion( "name of international region" );
  obj.setKontaktAnrede( "Mr" );
  obj.setKontaktEmail( "tester@test.org" );
  obj.setKontaktHausNr( "123" );
  obj.setKontaktLand( "DEU" );
  obj.setKontaktMobiltelefon( "030/123456" );
  obj.setKontaktNachname( "Mustermann" );
  obj.setKontaktOrt( "Berlin" );
  obj.setKontaktPlz( "12345" );
  obj.setKontaktStrasse( "example street" );
  obj.setKontaktTelefax( "030/123457" );
  obj.setKontaktTelefon( "030/123458" );
  obj.setKontaktVorname( "Max" );
  obj.setKontaktWebseite( "http://www.test.org/" );
  obj.setObjektHausNr( "124" );
  obj.setObjektLand( "DEU" );
  obj.setObjektOrt( "Berlin" );
  obj.setObjektPlz( "12345" );
  obj.setObjektStrasse( "example street" );
  obj.setProvision( "commission" );
  obj.setProvisionpflichtig( RandomUtils.nextInt( 0, 2 )==1 );
  obj.setProvisionshinweis( "notes about commission" );
  obj.setScoutKundenId( RandomStringUtils.randomAlphanumeric( 5 ) );
  obj.setScoutObjektId( RandomStringUtils.randomAlphanumeric( 5 ) );
  obj.setUeberschrift( "a nice title for the object" );
  obj.setWaehrung( Currency.getInstance( "EUR" ) );

  obj.setDatei1( new Datei( "test1.jpg", DateiTyp.BILD, DateiSuffix.JPG, "a nice image" ) );
  obj.setDatei2( new Datei( "test2.png", DateiTyp.BILD, DateiSuffix.PNG, "another nice image" ) );
  obj.setDatei3( new Datei( "test3.pdf", DateiTyp.GRUNDRISS_PDF, DateiSuffix.PDF, "a document with groundplan" ) );
  obj.setDatei4( new Datei( "http://www.test.org/", DateiTyp.LINK, null, "agency website" ) );
}
```

See a full example at [`Is24CsvWritingExample.java`](https://github.com/OpenEstate/OpenEstate-IO/blob/develop/Examples/src/main/java/org/openestate/io/examples/Is24CsvWritingExample.java).


Writing CSV in *IS24-CSV* format
--------------------------------

The `org.openestate.io.is24_csv.Is24CsvRecord` objects may also be printed into
a CSV file with the `org.openestate.io.is24_csv.Is24CsvPrinter` class.

The class `org.openestate.io.is24_csv.Is24CsvPrinter` provides a static
`create()` function, that creates a CSV printer on a `java.lang.StringBuffer`,
`java.lang.StringBuilder`, `java.io.File`, `java.io.OutputStream` or
`java.io.Writer`.

```java
import java.io.File;
import java.util.List;
import org.apache.commons.io.IOUtils;
import org.openestate.io.is24_csv.Is24CsvPrinter;
import org.openestate.io.is24_csv.Is24CsvRecord;

protected static void write( List<Is24CsvRecord> records, File file )
{
  System.out.println( "writing document" );
  Is24CsvPrinter printer = null;
  try
  {
    printer = Is24CsvPrinter.create( file );
    printer.printRecords( records );
    System.out.println( "> written to: " + file.getAbsolutePath() );
  }
  catch (Exception ex)
  {
    System.err.println( "Can't write document into a file!" );
    System.err.println( "> " + ex.getLocalizedMessage(), ex );
    System.exit( 1 );
  }
  finally
  {
    IOUtils.closeQuietly( printer );
  }
}
```

See a full example at [`Is24CsvWritingExample.java`](https://github.com/OpenEstate/OpenEstate-IO/blob/develop/Examples/src/main/java/org/openestate/io/examples/Is24CsvWritingExample.java).

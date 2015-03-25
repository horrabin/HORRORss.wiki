**v2.2.0**
  * Added the possibility to create custom date parsers

**v2.1.0**
  * Solved a bug getting the element link from Atom files
  * Added the possibility to create custom parsers

**v2.0.2**
  * Solved a bug parsing files with BOM character

**v2.0.1**
  * Solved a problem when parsing this date pattern yyyy-MM-dd'T'HH:mm:ss-HH:mm

**v2.0.0**
  * Code completely rebuild
  * API simplified removing unused objects and methods
  * Get dates as Date object instead of String
  * Added the ability to parse from an InputStream and a XML String
  * Fixed bug when getting items from Atom feeds

**v1.4.2**
  * Now is possible to parse feeds from https
  * Added the ability to get the description from "feed/entry/summary" if "feed/entry/content" is void in Atom feeds

**v1.4.1**
  * Error parsing channel elements in Atom feeds fixed
  * Project translated into English

**v1.4.0**
  * The license change to the LGPL.
  * Changes made in exception control.
  * A charset problem with parsing from a file fixed.
  * Support for ATOM dates added.

**v1.3.0**
  * Cache system to store the RSS feeds
  * Ability to define the charset.
  * Error fixed in method "parse(String URL)".

**v1.2.0**
  * Error parsing RDF modules fixed
  * Basic support for Atom feeds added.

**v1.1.0**
  * Added support fot the "enclosure" elements of RSS 2.0

**v1.0.0**
  * RSS 0.9x compatible
  * RSS 1.0 compatible
  * RSS 2.0 compatible
  * Atom compatible
  * Compatibility with GNU Classpath
  * Easy to use
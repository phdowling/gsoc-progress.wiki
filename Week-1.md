In the first week (May 25th to May 31st), I fully set up my development environment and began working with the discrete context vectors using Idio's Spotlight model editor.

## Spotlight Setup
### Requirements
Setting up Spotlight turned out to be more tricky than expected, but overall it's not that hard. The main things to watch are:
* Use Java version 7
* Use Scala version 2.9.x (I'm using 2.9.1-final)
* You *can* use Eclipse, but IntelliJ seems to be much easier to use with Spotlight

### Compiling
Things to watch out for:
* Just use `mvn package` to build Spotlight
* The compiled jar you can run is `dist/target/dbpedia-spotlight-0.7-jar-with-dependencies.jar`

### Running
* The scripts in bin *do* start Spotlight, but with the old Lucene backend, not the statistical backend (which is what you probably want to be using ;))
* Download the correct model data! I'm using the `en_2+2` model from [http://spotlight.sztaki.hu/downloads/](http://spotlight.sztaki.hu/downloads/)
* To run Spotlight, use e.g. `java -jar dist/target/dbpedia-spotlight-0.7-jar-with-dependencies.jar path/to/model http://localhost:2222/rest`
* To verify it works, open your browser to [http://localhost:2222/rest/annotate/?text=Berlin](http://localhost:2222/rest/annotate/?text=Berlin) and see if there's a link to the `Berlin` entity on DBpedia
## Running pitta on server as a self-contained jar:
* build it first
 * `bower install`
 * `mvn clean install`
* start: `sudo ./startup.sh`
* stop: `sudo ./shutdown.sh`

## Running pitta in Jetty
* build it
 * `bower install`
 * `mvn clean install -Pwar`
* run in jetty
 * download jetty
 * go to jetty directory and start it `java -jar start.jar`
 * deploy `target/pitta.war` or `target/pitta` directory into `jetty/webapps`

## Build cemu_UI
cemu_UI uses maven to manage all dependencies and to build the Software. In order to build cemu_UI
make sure you have [Maven](https://maven.apache.org/) and the latest version of java 8 oracle jdk installed.

At first you need to clone cemu_UI `git clone https://github.com/Seil0/cemu_UI.git`, if you have done that go to the root folder of cemu_UI and build the cemu_UI package with `mvn package`. The final package can be found in /target.

### Cloud sync
If you want to build a version that supports the cloud sync, you need to add a "client_secret.json" in "resources/". For more information have a closer look at [developers.google.com](https://developers.google.com/api-client-library/python/guide/aaa_client_secrets). The default client_secret is not included for security reasons.

## Used libraries and apis
### libraries
* JFoenix: https://github.com/jfoenixadmin/JFoenix
* minimal-json: https://github.com/ralfstx/minimal-json
* sqlite-jdbc: https://github.com/xerial/sqlite-jdbc
* Apache commons io: https://commons.apache.org/proper/commons-io/
* Apache commons logging: https://commons.apache.org/proper/commons-logging/
* Apache commons codec: https://commons.apache.org/proper/commons-codec/
* Apache Log4j 2: https://logging.apache.org/log4j/2.x/
* Google Drive Api libraries: https://developers.google.com/drive/
* zip4j

### apis
* smmdb: https://github.com/Tarnadas/smmdb
* Google Drive Api https://developers.google.com/drive/

## coding style
https://github.com/Seil0/cemu_UI/blob/master/CONTRIBUTING.md#java-sytleguide

## Version schema and naming
cemu_UI is always named after a song from a random Nintendo Game.
* v0.1.x: "Throwback Galaxy"
* current(v0.2.x):  "Puzzle Plank Galaxy"
* v0.3.x:  ""

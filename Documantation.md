## building cemu_UI

1) read the license
2) download/clone the git repository
3) make sure you have the latest version of java 8 oracle jdk installed
4) if want to use the cloud integration a client-secret is needed in "resources/client_secret.json" see [google doc](https://developers.google.com/api-client-library/python/guide/aaa_client_secrets). The default is not included for security reasons.
5) place the unzip repository into your workspace and start eclipse, project should now be there or import the project to your workspace

this will be reworked soon!

## Used libraries and apis
* JFoenix: https://github.com/jfoenixadmin/JFoenix
* minimal-json: https://github.com/ralfstx/minimal-json
* sqlite-jdbc: https://github.com/xerial/sqlite-jdbc
* Apache commons io: https://commons.apache.org/proper/commons-io/
* Apache commons logging: https://commons.apache.org/proper/commons-logging/
* Apache commons codec: https://commons.apache.org/proper/commons-codec/
* Apache Log4j 2: https://logging.apache.org/log4j/2.x/
* Google Drive Api libraries
* zip4j

## coding style
unfortunately there is no coding style yet

## Version schema and naming
cemu_UI is always named after a song from a random Nintendo Game.
* current: "Throwback Galaxy"
* v0.2.x:  "Puzzle Plank Galaxy"
* v0.3.x:  ""

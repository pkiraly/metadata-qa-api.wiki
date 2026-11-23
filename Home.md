Welcome to the metadata-qa-api wiki!

## Check if there are updatable dependencies

```bash
mvn versions:display-dependency-updates
```

# Deploy to Maven central

In order to be enabled to deploy artifacts to Maven central you should have credentials. Once you have a username and a password, edit `~/.m2/settings.xml` and add them.

## Deploy a snapsot version

```
mvn clean deploy -Pdeploy
```

## Deploy a production version

* remove "-SNAPSHOT" string from <version>
* build and deploy
```
mvn clean deploy -Pdeploy
```
* visit https://oss.sonatype.org#welcome
* login
* → Build promotion → staging repositories
* find the repository
* close it

### after deployment
* git tag -a vX.X.X -m "Version X.X.X - description"
* git push --tags
* git branch -m vX.X.X-SNAPSHOT vX.X.X-SNAPSHOT
* edit pom.xml and VersionTest.java
* mvn clean tests
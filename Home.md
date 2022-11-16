Welcome to the patch-filters wiki!


How to make release:

`VERSION="1.4.0"`

```
mvn versions:set -DnewVersion=$VERSION-SNAPSHOT && mvn versions:commit
git add pom.xml && git commit -m "config: update to $VERSION-SNAPSHOT" && git push
mvn -e -Pgpg release:prepare 
mvn -e -Pgpg release:perform
```
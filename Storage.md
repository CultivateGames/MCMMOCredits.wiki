The plugin can currently store player data using 3 database types: SQLITE, H2 or MYSQL. The database is managed through config.yml in the Settings section.
```yml
settings:
  //...other settings...
  database:
    type: SQLITE
    host: 127.0.0.1
    name: database
    user: root
    password: passw0rd+
    port: 3306
    ssl: true
```

# Adding Database Types
PRs are welcome for additional database types. Refer to example Database classes [here.](https://github.com/CultivateGames/MCMMOCredits/tree/master/src/main/java/games/cultivate/mcmmocredits/database/types)

```java
TODO: stubs
```
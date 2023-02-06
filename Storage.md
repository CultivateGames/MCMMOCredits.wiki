The plugin can currently store player data using 2 database types: SQLite, and MySQL. The database is managed through config.yml in the Settings section.
```yml
settings:
  add-user-message: true
  database-type: SQLITE
  debug: 'true'
  send-login-message: 'true'
  user-tab-complete: true
  mysql:
    host: 127.0.0.1
    name: database
    user: root
    password: passw0rd+
    port: 3306
    ssl: true
```

### Adding Database Types
PRs are welcome for additional database types. You can refer to the DAOProvider and UserDAO classes for information as to how they are currently implemented.
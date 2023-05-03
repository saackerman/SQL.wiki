[[__TOC__]]

# SQL Tips and Tricks
There are tips and tricks I forget as a into and out of multiple languages (powershell, SQL, KQL, API, YAML)

# Date filtering
```SQL
dateadd(DD,-1,getdate())
```

[ref](https://learn.microsoft.com/en-us/sql/t-sql/functions/dateadd-transact-sql?view=sql-server-ver16)
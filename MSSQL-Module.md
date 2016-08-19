The MSSQL module allows you to run SQL directly against an open SqlConnection. The SqlConnection will use a connection string that you can pass through.

SQL that will be run can either be passed directly through the palette, or you can specify a path to a SQL file which contains the SQL to be run. You also have the option to specify a "notIf" clause, more info is below but in general if this query evaluates to true then the main SQL will not be executed.

* [Properties](#properties)
* [Paint](#paint)
* [Erase](#erase)

### Properties

| Key | Type | Description | Values |
| --- | ---- | ----------- | ------ |
| connectionString | string | The connection string to connect to the required database | - |
| sql | string | [Optional] Line of SQL to `INSERT`, `UPDATE` or do what ever you wish to the database | - |
| sqlFile | string | [Optional] This is a path to a SQL file containing the SQL you wish to be executed | - |
| notIf | string | [Optional] A `SELECT [TOP 1] * FROM etc.` only query that will be wrapped within an `IF EXISTS(...)` statement. If this query returns data then the main SQL/file will not be executed  | - |

### Paint
The following is an example of using the MSSQL module to insert some data into a table, but to only insert the data if it doesn't already exist:

```JSON
{
    "paint": [
        {
            "type": "ms-sql",
            "connectionString": "server=(local);Database=Example;Trusted_Connection=True;",
            "sql": "INSERT INTO [SomeTable] VALUES ('value', 1001)",
            "notIf": "SELECT TOP 1 * FROM [SomeTable] WHERE SomeValue = 'value'"
        }
    ]
}
```
The above will first attempt to evaluate the specified `notIf` query. This query will be wrapped within a statement in the module such as below:

```sql
IF EXISTS (SELECT TOP 1 * FROM [SomeTable] WHERE SomeValue = 'value')
BEGIN
    SELECT 1
END
ELSE
BEGIN
    SELECT 0
END
```

Therefore, if your query returns data, then the value is 1, otherwise 0. If 1 is returned then the module exits, otherwise if 0 is returned then the module will execute the SQL/file passed.

Here, the SQL of `INSERT INTO [SomeTable] VALUES ('value', 1001)` will be executed, inserting the values into the `SomeTable` table.

### Erase
The erase section is identical to the paint section.

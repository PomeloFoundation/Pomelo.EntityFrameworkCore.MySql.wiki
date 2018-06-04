## ServerVersion

Since 2.1.0.  Informs the provider of the capabilities of the MySQL server.  If you are using an older version such as MySQL 5.5, you will want to specify this option.

Default: latest version of MySQL Server

```csharp
                services.AddDbContext<AppDb>(
                    options => options.UseMySql(connection,
                        mysqlOptions =>
                        {
                            mysqlOptions
                                .ServerVersion(new Version(5, 7, 17), ServerType.MySql);
                        }
                ));
```

## CharSetBehavior, AnsiCharSet, UnicodeCharSet

Since 2.1.0.  These 3 options control how Character Sets are appended to String columns.

Default: if string columns are marked as ANSI strings, they will be created with `CHARACTER SET latin1` by default.  

Example:

```csharp
                services.AddDbContext<AppDb>(
                    options => options.UseMySql(connection,
                        mysqlOptions =>
                        {
                            mysqlOptions
                                .CharSetBehavior(CharSetBehavior.AppendToAllColumns)
                                .AnsiCharSet(CharSet.Latin1)
                                .UnicodeCharSet(CharSet.Utf8mb4);
                        }
                ));
```
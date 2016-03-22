##How to run Apartment Booking application
**1. Create the database DBBookings.**
In order to create DBBookings database run Microsoft SQL Server,  create 3 new queries and copy all content from create.sql, insert.sql, procs.sql files which are defined in ApartmentBooking.Database solution. Run all queries in the following way: 1 - create.sql, 2 - insert.sql, 3 - procs.sql. In order to delete database create new sql query in SqlServer, copy all content from delete.sql (ApartmentBooking.Database solution) and run query.

**2. Connect to DBBookings.** 
Open App.config file and add block `<connectionStrings> </connectionStrings>`  between `<configuration>` and `</configuration>` strings. Connection string has to be described as:
    `<connectionStrings>`
      `<add name="DBBookings" connectionString="Server=myServerName;Database=DBBookings;`
    `User Id=myUsername;Password=myPassword;"/>`
    `</connectionStrings>`

`myServerName` – name of your server;

`myUsername` - Sql Server login for Sql Authentification;

`myPassword` – Sql Server password for Sql Authentification.

If you use Windows Authentification, insert this connection string:

`<add name="DBBookings" connectionString="Data Source=(local)\SQLEXPRESS; Initial Catalog=DBBookings; Integrated Security=True; Pooling=False"/>`

**3.Login in application.**
To log in use next accounts:

| Login        | Password      |
| -------------|:-------------:|
| login_1      | password_1    |
| login_2      | password_2    |



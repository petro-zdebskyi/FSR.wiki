#Requirements:
1. Sql Server 2014
2. Sql Server 2014 Management Studio 2014
3. .NET Framework 4.5.2

#Before the start working
##First Step
Create your database. Create and execute query "CREATE DATABASE FSR" by Sql Server Management Studio 2014.

##Second Step
In the folder of the project, open the folder FSR.DesktopUI, here open file App.config by text editor(Windows Notepad, Notepad++) and change fourth line. In this line `<add name="FSR" connectionString="Server=LENOVO-PC\SQLEXPRESS;Database=FSR;Trusted_Connection=True"/>` you should change `Lenovo-PC\SQLEXPRESS` into your server name if it has windows authentication, or you have also change `Trusted_Connection=True` into `User=sa;Password=123456;` where `sa` your user name, `123456` your user password.

##Third Step
Execute sql scripts by Sql Server Management Studio 2014. In the folder of the project, open the folder `FSR.Database`, here execute script called `create.sql` to create database tabels. After execute script called `insert.sql` to insert primary information in database. After that execute script called `procs.sql` to create stored procedures. Do not execute script `delete.sql` because it delete all database objects it is only for developer
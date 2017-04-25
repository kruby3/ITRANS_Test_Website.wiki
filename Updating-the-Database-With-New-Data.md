Every few weeks, you will be given more test data to be used in your reports to gauge efficacy. In order for Tableau to render graphs from your data, it will first have to connect to a data source. This means you will need to load the test data into a database. 

There were two methods that we used:
1) Amazon RDS Hosting
2) Local Database Storage

## Amazon RDS

If you choose to use Amazon RDS, you can eliminate the need of having each individual group member creating a new local database then importing the dump data in via pg_restore or pgAdmin. Everyone is on the same page, and so everyone is connected to the same data source. However, one person still needs to update or create a new database in RDS everytime there is new data. If going with the cloud approach, do the following

1) create an account on Amazon Web Services
2) go to services -> RDS 
3) click launch DB instance
4) choose the postgreSQL option then choose all default options for free tier (otherwise get some free AWS credits with github student developer pack) and then choose name and password for the instance
5) connect to your instance through command prompt or pgAdmin by using your endpoint name and then create a new database that you will later house your test data in
6) within your postgreSQL bin directory type this in the command prompt and replace path, endpoint, username, etc. with your own information: __psql -f C:\pathtofile\dumpdata --host endpointname --port portNum --username user --password -d dbname__
7) enter your password you set for your RDS instance and you can confirm whether the data has been loaded through pgAdmin

Every time you get new test data, repeat this process with a new instance or empty the database in the current instance and re-import your test data.

## Local Database 

All test data is through postgres, a relational database management system. Thus, if you choose to go the local database route, you need to install postgres (or postgres.app for Mac users). When installing, it might prompt you for a password, so be sure to remember that. After installation, you can import test data into your database by

1) creating a database with a name
2) calling the pg_restore command

This can be done either through the command line or through pgAdmin. If you're inexperienced, I recommend using pgAdmin.
In command promptlogin to postgres as default user "postgres" through the command __psql -U postgres__ which then prompts for your password. Type __create database dbname;__ then quit the postgres client and enter this in the command line: __pg_restore -d dbname -U postgres -C C:\pathtofile\dumpdata__. Also look at postgres documentation if you get stuck.

## Connecting to Tableau Desktop

Now that your data has been loaded into a database, you can now connect to a data source in Tableau Desktop and build your reports! When you open up Tableau Desktop, you will see this screen:

![](http://i.imgur.com/QUtwGHD.png)

Pick the postgreSQL option. Type in your AWS endpoint or "localhost" if doing this locally. Input all other information and credentials. 

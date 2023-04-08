## Welcome to the EB project documentation!

It's important to keep in mind that whenever a new table is created or any changes are made to the existing tables like column name change or adding a new column, it is necessary to run the migrations. This is because without running the migrations, the changes made to the database will not be reflected in the application, and it can cause inconsistencies and errors in the application. Therefore, it is crucial to ensure that every time there is a change in the database schema, the migrations are run to keep the application in sync with the database.

In our project, we are using the **mysql-migrations** library from NPM to manage the database.

To run migrations, please navigate to the backend folder named **PRO**. From there, you can access the database folder and find the **migrate.js** file, which is responsible for running the migration scripts and connecting to the database.

Inside the migrations folder, you will find the individual migration files for the database tables. To run the migrations, please copy the name of the specific migration file and follow the example provided in the image below.

***


**Remember, good code is like a good joke - it needs to be properly executed.** 

**So keep coding with joy and always aim to make your code both functional and fun!**

***

**Happy coding!**

<img width="543" alt="EB Migrations" src="https://user-images.githubusercontent.com/97085673/230704043-a95c1d18-4bfc-4f07-a263-4af9009e80d0.png">

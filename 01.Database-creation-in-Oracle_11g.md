### Database creation in Oracle 11g
The below steps are executed and tested in Windows 10.

**Step 1:** Install Oracle in the system.

**Step 2:** To check whether the oracle exists in your machine or not.

     Open command prompt and run this command – “sqlplus/nolog” you should be able to see the below message in command prompt.

     Note:
             o sqlplus -  provides access to utilize sqlplus, 
             o The "/nolog" parameter means "start sqlplus, but do not log into a database

![01](https://github.com/Avinashgurugubelli/OracleSQL/blob/master/Notes/docs/images/db_creation/01.png)

**Step 3:**  Go to window search and type “database configuration assistance”. When ever
you complete the oracle installation you will get this database configuration assistance.
Once you click and open the app. below window will open.
![02](https://github.com/Avinashgurugubelli/OracleSQL/blob/master/Notes/docs/images/db_creation/02.png)

**Step 4:**  Click next

**Step 5:**  Select a create database in the application window and click next.
![03](https://github.com/Avinashgurugubelli/OracleSQL/blob/master/Notes/docs/images/db_creation/03.png)

**Step 6:**  Follow the below highlighted steps.

![04](https://github.com/Avinashgurugubelli/OracleSQL/blob/master/Notes/docs/images/db_creation/04.png)
![05](https://github.com/Avinashgurugubelli/OracleSQL/blob/master/Notes/docs/images/db_creation/05.png)
![06](https://github.com/Avinashgurugubelli/OracleSQL/blob/master/Notes/docs/images/db_creation/06.png)

Select use the same administrative password for all accounts (it is up to you whether to use the same or not, but keep a note of all these passwords.)

![07](https://github.com/Avinashgurugubelli/OracleSQL/blob/master/Notes/docs/images/db_creation/07.png)

Click next and Yes.

![08](https://github.com/Avinashgurugubelli/OracleSQL/blob/master/Notes/docs/images/db_creation/08.png)

I want to save it to the custom location you can save it anywhere

![09](https://github.com/Avinashgurugubelli/OracleSQL/blob/master/Notes/docs/images/db_creation/09.png)
![10](https://github.com/Avinashgurugubelli/OracleSQL/blob/master/Notes/docs/images/db_creation/10.png)
![11](https://github.com/Avinashgurugubelli/OracleSQL/blob/master/Notes/docs/images/db_creation/11.png)
![12](https://github.com/Avinashgurugubelli/OracleSQL/blob/master/Notes/docs/images/db_creation/12.png)
![13](https://github.com/Avinashgurugubelli/OracleSQL/blob/master/Notes/docs/images/db_creation/13.png)
![14](https://github.com/Avinashgurugubelli/OracleSQL/blob/master/Notes/docs/images/db_creation/14.png)

Save the configuration file for future reference.

![15](https://github.com/Avinashgurugubelli/OracleSQL/blob/master/Notes/docs/images/db_creation/15.png)
![16](https://github.com/Avinashgurugubelli/OracleSQL/blob/master/Notes/docs/images/db_creation/16.png)

Wait for installation, until it reaches 100%.

![17](https://github.com/Avinashgurugubelli/OracleSQL/blob/master/Notes/docs/images/db_creation/17.png)
![18](https://github.com/Avinashgurugubelli/OracleSQL/blob/master/Notes/docs/images/db_creation/18.png)

**Step 7:**  Now open new command prompt and type

      set oracle_sid = sampleDB

      Note:  sampleDB  - is the name I have given while creation, provide your database name here.

**Step 8:** Now type _sqlplus/nolog_ in the same command prompt.
   Run the below commands:

      conn sys as sysdaba;

      Enter password: (just hit enter key in the keyboard)

You should get the below message.

![19](https://github.com/Avinashgurugubelli/OracleSQL/blob/master/Notes/docs/images/db_creation/19.png)


**Step 9:** Now create a user

       Syntax:  create user USERNAME identified by PASSWORD;

       Command: create user admin identified by admin;

**Step 10:** Give permissions to the created user:

        Syntax: grant dba to USERNAME
        Command: grant dba to admin;  (admin is the username which I provided in step 9)


**TO Test:**

Open another command prompt. And type 
      sqlplus/nolog

      conn admin

      Enter password: in my case “admin”

You should get the below output

![20](https://github.com/Avinashgurugubelli/OracleSQL/blob/master/Notes/docs/images/db_creation/20.png)


**Connection in SQL developer:**
![21](https://github.com/Avinashgurugubelli/OracleSQL/blob/master/Notes/docs/images/db_creation/21.png)
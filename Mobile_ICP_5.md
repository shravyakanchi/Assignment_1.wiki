# Welcome to ICP_12 Wiki!

## Details of the Group: 
### Mobile ICP_5:
<br>ICP Group number : 23 
<br>Names : Shravya Sri Kanchi, Lakshmi Manjusha Namburi.
<br>Email : skff4@umsystem.edu , mnb2v@umsystem.edu.

### Partner Details : 
<br>Partner Name : Lakshmi Manjusha Namburi
<br>Partner Email : mnb2v@umsystem.edu
<br>Partner's Repository : https://github.com/UMKC-APL-WebMobileProgramming/ICP12-ManjushaNamburi


## Given Task :  For this ICP we have been asked to do the following: 
* Add the following functionalities to the given Sql lite source code : 
1. Deleting employee or employer details.
2. Updating employee details.

* Add the following functionalities to the given Firebase source code : 
1. Logout feature.
2. Delete feature.

### Description about the "Employee/Employer" with SQL lite Task: 
* Initially we are provided with the source code for an application that contains Employee and Employer activity.
* The Employer activity application consists of the following fields : Company Name, Description, Established date and the Employee activity consists of  the following fields : Employee first name, Employee Last name, Date Of Birth, Job Role, Joining Date and Company Name.
* In order to implement the delete functionality, I have added the deleteFromDB() function in order to delete the records from the database.
* I have created an instance for the database and used the Where clause to select the record to be deleted.
* I have also added UpdatetoDB() function for updating the employee records then I have created an instance for the database and used the Where clause to select the record to be updated as well.

### The below screen shots are the code snippets for the SQL lite task:
#### The below is the screenshot for activity page
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2012/SQLite_activity_code.PNG)
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2012/SQLite_code.PNG)

### Description about the "Signing/Signup" with Firebase Task: 
* I have added Logout Feature to the application.
* In the Java file I have added the functionality for Logout button which when clicked we will get redirected from home page to sign in page. 

### The screen shots of code snippets for this task : 
#### The below are the screenshots for the Delete, logout and home page code : 
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2012/Firebase_homeactivity_code.PNG)
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2012/Firebase_home_code.PNG)

#### The below is the screenshot of the database: 
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2012/Firebase_database.PNG)

## Description of how the "Employer/Employee" activity and "Login/Logout"  Application works:
* Using Sqlite, Initially, the Home Screen has the Employee/employer buttons which when clicked the user can enter the details of the respective activities the employee/employer. 
* After the details we have added the update and delete buttons to the employee page which when clicked the user can update the details of the employee or delete the existing details respectively.
* Using Firebase we have created the Delete and logout buttons to the existing user details page which when clicked the user can delete the details of the user as well as logout after signing in.

### Below are the screenshots of the output for the Mobile application: 

#### The below is the screenshot of the Home screen of the "Employee/Employer" Activity Page: 
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2012/SQLite_homepage.PNG)

#### The below is the screenshot of the screen for entering Employee Details :
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2012/SQLite_employee.PNG)

#### The below is the screenshot of the screen for entering Employer Details
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2012/SQLite_employer.PNG)

#### The below is the screenshot of the Home Screen: 
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2012/Firebase_home.PNG)

#### The below is the screenshot of the Realtime database: 
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2012/Firebase_realtimedatabase.PNG)

#### The below is the screenshot of the Sign in screen: 
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2012/Firebase_signin.PNG)

#### The below is the screenshot of the Sign up screen:
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2012/Firebase_signup.PNG)

#### The below is the screenshot of the Logout and Delete screen:
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2012/Firebase_update_delete.PNG)





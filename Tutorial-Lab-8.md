Name: Revanth Chakilam
***
ClassID: 9
***
StudentID: 16241583    
***
Lab Assignment #8
***

#  Complete the following tasks 
## > Extend your application created in Lab tutorial 7 with the following: 
### Use at least one Cordova plugin related to your project
### Use Yslow to analyze the performance of all your HTML
### Deploy your application to your android device
***
## 1 - Use at least one Cordova plugin related to your project

### Cordova Date Picker: 

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab8/Documentation/app3.jpeg)

### When the user tries to fill in the DOB, the date picker plugin pops up with an option to scroll and select a date which also picks the day. The time is the additional feature and can be implemented based on the requirement.

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab8/Documentation/app4.jpeg)

### After the user selects the date using the date picker the respective date must be placed in the date column. To achieve this the date is assigned with a ng-model and using the scope of the variable, the output of the date picker is assigned to the date value.

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab8/Documentation/app5.jpeg)

-- code snippet

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab8/Documentation/code_dateplugin.JPG)

***

## Additional plugins implemented and incorporated in the application
### -> App Version
### -> Flash Light
### -> Battery Status

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab8/Documentation/app7.jpeg)

### App Version: On clicking the app version button, a pop up will be shown displaying the installed version of the application.

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab8/Documentation/app8.jpeg)

-- code snippet
![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab8/Documentation/code_appversion.JPG)

### FlashLight: 
### Flash on button switches the flashlight to ON mode.
-- code snippet

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab8/Documentation/code_flashon.JPG)

### Flash off button switches the flashlight to OFF mode.
-- code snippet

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab8/Documentation/code_flashoff.JPG)

### Battery status: This plugin features the option to view the battery status whenever the power cable is plugged in and plugged out.

### Plugged in: A pop-up alerts the user displaying the mode of charging and the battery percentage status.

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab8/Documentation/app9.jpeg)

### Plugged out: A pop-up alerts the user displaying the charging has been removed and the battery percentage status.

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab8/Documentation/app10.jpeg)

-- code snippet

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab8/Documentation/code_batteryplugin.JPG)

***

## 2 - Use Yslow to analyze the performance of all your HTML

### YSlow analyzes web pages and suggests ways to improve their performance based on a set of rules.
### a) YSlow for login page 

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab8/Documentation/yslow_login.JPG)

### b) YSlow for register page: When user prefers to create an account, he/she can view the register page

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab8/Documentation/yslow_register.JPG)

### c) Yslow for the plugins page

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab8/Documentation/yslow_home.JPG)

### d) Yslow for the Home page where the user can search any audio album.

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab8/Documentation/yslow_search.JPG)

### e) YSlow for the Sign out page

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab8/Documentation/yslow_signout.JPG)

***
## 3 - Deploy your application to your android device

### Login Page: Login page contains 2 buttons,  “Login” and “Create a new account”

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab8/Documentation/app1.jpeg)

### Register Page: Register page allows user to create a new account

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab8/Documentation/app2.jpeg)

### User can provide all the basic details, DOB using Cordova date picker and sign up which redirects to home page.

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab8/Documentation/app5.jpeg)

### Plugins page: This page has 5 cordova plugins implemented

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab8/Documentation/app7.jpeg)

***
## The application uses two API
## 1- SoundCloud API - https://developers.soundcloud.com
## 2- SoundCloud SDK
### The home page looks like below: 
![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab7/Documentation/app1.JPG)

### The menu tab contains various options. When the user clicks on search option, it shows as below where user can search either the albums or singers.
![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab7/Documentation/app2.JPG)

### If the user searches with pop singer name, it gives the result as below.

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab7/Documentation/app3.JPG)

### When the user selects the particular song, a pop up shows up with the option to play.
![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab7/Documentation/app4.JPG)

### The user can either pause the song or close the pop-up window by hitting close option on right corner of the pop-up.

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab7/Documentation/app5.JPG)

### The user can search with any pop hits/Albums/top hits in any year etc
![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab7/Documentation/app6.JPG)

### When the user clicks the browse option in the menu on the left-hand side: The result displays with various options like different kinds of music. User have the option directly to select and listen to the music.
 
![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab7/Documentation/app7.JPG)
### About us option from the menu bar will take the app to the developer site of the Sound cloud.
![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab7/Documentation/app8.JPG)

### On clicking the Sign out option, user can log off and has the option to go back to the home page.
![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab7/Documentation/app9.JPG)

***

## Validations: Login page validation when user leaves any of the fields empty.

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab8/Documentation/loginValidation.jpeg)
*** 
                                               THE END
 
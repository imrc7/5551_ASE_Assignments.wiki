Name: Revanth Chakilam
***
ClassID: 9
***
StudentID: 16241583    
***
Lab Assignment #9
***
# Using Node.js Express Framework, complete the following tasks.
# 1. Create a Private REST service that is Mashup of at least two public REST services. 
# 2. Use this private web service in your web/mobile/hybrid application
# 3. Try to use a different web service and create some good use case 
# 4. The Application should have good UI/UX. 
***
# Solution: 
## This project consists a Mashup of two public REST services
### 1 - Google Knowledge Graph Search API 
### 2 - Google Image Search API 

### The landing page looks like below: The user has an ability to search and view details like role and description and image of his search. 

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab9/Documentation/Home1.JPG)

### Let's suppose a user is trying to do a search by entering some value in the search field. Here in the below example, the user is trying to search about Virat Kohli.

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab9/Documentation/Home2.JPG)

### User hits the search button, which gives two results.

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab9/Documentation/Home3.JPG)

### The first search gives the data result using Google Knowledge Graph Search API.
### The data that we are able to view is fields like Role, description, and a link to Wikipedia.

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab9/Documentation/Home4.JPG)

### The second search gives the image of the searched query using the Google Image Search API.

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab9/Documentation/Home5.JPG)

### Before the node is started, the search does not give any result for the query. To start the node, we need to open the command prompt and from the current directory, we need to start the node by giving the command node.wenservice.js
### Once the app is listening, we are good to search.

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab9/Documentation/cmd1.JPG)

### For each time, the user is trying to search any query, a log is printed in the console for a successful search.

![](https://github.com/revanthchakilam/5551_ASE_Assignments/blob/master/Lab9/Documentation/cmd2.JPG)

***
***


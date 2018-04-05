Welcome to the 5610projects wiki!

In this team project we intend to develop a website named ShakePaw. At the present stage, we envision the main function of this website to be the personal blog for Noodle, a Maltipoo belongs to our group member Yunke Li, and Emma, a Samoyed belongs to Wendi Luo, we plan to put some interesting life stories and pictures of them. Other than this, we also plan to let this website served as a social platform for pets and their owners. Registered users can upload pictures and provide some basic information like gender, breed, age, location of their dog.
Milestone:
Mar 15:  first group meeting: discuss the function of the website. Division of workload.

Milestone:
Mar 15:  first group meeting: discuss the function of the website. Division of workload. 
Mar 22 : decide the layout and logic of the website, draw flow of webpage
(https://drive.google.com/file/d/1ziIHRT-waVgDpJL4VgkQfSjKOb34tfbg/view?ts=5ab31ee9)
Mar 29: start the backend of the website. Use Express and Mongoose.
April 7:  Complete all the static pages.
April 10:  Finish the filter part.
April 16:  Wrap up the project, bug fixing. 
Mar 22 : decide the layout and logic of the website, draw flow of webpage
Mar 29: start the backend of the website. Use Express and Mongoose.
April 7:  Complete all the static pages.
April 10:  Finish the filter part.
April 16:  Wrap up the project, bug fixing. 




Database Schema: 
Post Schema:

Property    Data type
Content      String
User         User
dateCreated  Date


Comment Schema:

Property    Data type
Content      String
Post         Post
User         User
dateCreated  Date

userSchema:

Property   Data type
Username   String
Password   String
Name       String
Email      String
Phone      String 
Breed      String
Size       Number
Age        Number
Gender     String
Posts      Post
dateCreated Date



RESTful api: 


Post  /api/user  createUser
Get /api/user    findUserByUsername
Get /api/user    findUserByCredentials
Get /api/user/:userId   findUserById
Put /api/user/:userId   updateUser
Delete /api/user/:userId  deleteUser









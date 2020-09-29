Welcome to the CS651 wiki!

Welcome to the Photosite wiki! 

**# Description ** Application Name: Photosite in Ruby on Rails using SQLlite Database 

Description: In this project the first url:user/index will display the a webpage that lists the information of all the users (userid, first name, last name). Clicking on the users first name , which is a link will navigate to the second url :/photo/index/id .This page will display the user photo, photo creation time , comments on that photo and comment created time, name of the user who commented.

Demonstration of Project:```` This is the first page showing the list of users with their id’s and names. Here the ‘first-name’ should be a link to the user’s respective page containing their photos and comments. I have the user id as the link.


![user_index](https://user-images.githubusercontent.com/50223742/94516902-b620ca80-01db-11eb-8d5a-73afd958a702.png)

Given below are examples of the pages of each user, displaying their photo, comments and date.

![user_id](https://user-images.githubusercontent.com/50223742/94517136-229bc980-01dc-11eb-8409-ec60cc5defc0.png)

![photo_user_link](https://user-images.githubusercontent.com/50223742/94517280-773f4480-01dc-11eb-93a2-3defb697006c.png)

The photos are uploaded in Amazon AWS S3 bucket with bucket name : vaibhavphotosite as shown in below screenshot

![S3 bucket](https://user-images.githubusercontent.com/50223742/94529839-179e6480-01ef-11eb-96c6-c31fa1f738bf.png)

Here one can see in "inspect" page that source of images is AWS S3 bucket vaibhavphotosite

 ![bucket link in image](https://user-images.githubusercontent.com/50223742/94529948-3bfa4100-01ef-11eb-9d30-c270a7ec4a8e.png)
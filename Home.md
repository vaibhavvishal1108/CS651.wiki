Welcome to the CS651 wiki!

# **Section 1**

Welcome to the Photosite wiki! 

**# Description ** Application Name: Photosite in Ruby on Rails using SQLlite Database 

Description: In this project the first url:user/index will display the a webpage that lists the information of all the users (userid, first name, last name). Clicking on the users first name , which is a link will navigate to the second url :/photo/index/id .This page will display the user photo, photo creation time , comments on that photo and comment created time, name of the user who commented.

# **Section 2**

Demonstration of Project:```` This is the first page showing the list of users with their id’s and names. Here the ‘first-name’ should be a link to the user’s respective page containing their photos and comments. I have the user id as the link.


![user_index](https://user-images.githubusercontent.com/50223742/94516902-b620ca80-01db-11eb-8d5a-73afd958a702.png)

Given below are examples of the pages of each user, displaying their photo, comments and date.

![user_id](https://user-images.githubusercontent.com/50223742/94517136-229bc980-01dc-11eb-8409-ec60cc5defc0.png)

![photo_user_link](https://user-images.githubusercontent.com/50223742/94517280-773f4480-01dc-11eb-93a2-3defb697006c.png)

The photos are uploaded in Amazon AWS S3 bucket with bucket name : vaibhavphotosite as shown in below screenshot

![S3 bucket](https://user-images.githubusercontent.com/50223742/94529839-179e6480-01ef-11eb-96c6-c31fa1f738bf.png)

Here one can see in "inspect" page that source of images is AWS S3 bucket vaibhavphotosite

 ![bucket link in image](https://user-images.githubusercontent.com/50223742/94529948-3bfa4100-01ef-11eb-9d30-c270a7ec4a8e.png)

# **Section 3**
Docker Hub

![docker](https://user-images.githubusercontent.com/50223742/94530972-b5defa00-01f0-11eb-8e1a-c3bd52ac6d9d.png)

**EC2**

Launch EC2 instance with following screenshots of settings

![ec2 instance ami](https://user-images.githubusercontent.com/50223742/94535930-fccfee00-01f6-11eb-95ad-f9b45fa055ce.png)

![ec2 instance storage](https://user-images.githubusercontent.com/50223742/94536072-2c7ef600-01f7-11eb-85c0-c9934d36c2f0.png)

![ec2 review](https://user-images.githubusercontent.com/50223742/94536175-4f110f00-01f7-11eb-9994-055707c10a70.png)


Now we can see our EC2 instance running 

![ec2 running instance](https://user-images.githubusercontent.com/50223742/94537748-0574f400-01f8-11eb-9f0b-c506622dfec2.png)


# **Section 4**
Discussion of part not implemented

Deployment on Amazon EC2 not implemented as some errors keep coming up while installing docker or something wrong in docker file or some step missing while pulling up image. 

# **Section 5**
Special Issue 1 When an instance stops running we can freeze it by using AMIs (Amazon Machine Image). This will store a state of the application and there won't be any data loss. For Complete implementation we need to create an Amazon S3 bucket and export this EC2 image to it. However, our account is free tier so this is not possible.

# **Section 6**
Special Issue 2 The solution to IP address changing is creating Elastic IPs. In EC2 we can create elastic IPs and allocate them to one instance. This way we can have the same IP even if the Instance stops or reboots.

# **Section 7**
In Amazon EC2 the user has to do most of the installation (of ruby, gems, etc.) and push/pull of images. In ElasticBeanstalk this is done automatically. Another difference is that EBS is completely free of cost unlike EC2.

Project Status Successfully completed project. Indcluded all aspects - Docker push, Amazon Instance, Image pull and Application run.

# **Section 8**

Youtube Demo: https://www.youtube.com/watch?v=a2Qx8WrQzaA

We will use SSH client Putty for connecting to our instance

Add public IPv4 address of our instance in host/IP address field of Putty

![putty1](https://user-images.githubusercontent.com/50223742/94772651-f2386480-036e-11eb-85fe-73d769f63013.png)

Type in the username in "Data" tab of Putty, in my case it is:

_"ubuntu"_

![putty2](https://user-images.githubusercontent.com/50223742/94772670-fe242680-036e-11eb-9984-d3de9341e4db.png)

Browse and put in the private key for our instance (.ppk version converted from .pem version, through puttygen)

![putty3](https://user-images.githubusercontent.com/50223742/94772695-08462500-036f-11eb-858c-19fa7b968c25.png)

Next click open, and our instance should be connected

![9](https://user-images.githubusercontent.com/50223742/94772471-8eae3700-036e-11eb-9f0d-9af75c6ca2fc.png)

**NEXT**

Install Docker on our EC2 instance with following commands

_sudo apt-get update_

_sudo apt-get install docker-ce docker-ce-cli containerd.io_

![10](https://user-images.githubusercontent.com/50223742/94773298-54459980-0370-11eb-9492-818725c33f41.png)


**Next**

Pull docker image from docker hub

_docker pull vaibhav1108/photosite-web_

![10](https://user-images.githubusercontent.com/50223742/94773298-54459980-0370-11eb-9492-818725c33f41.png)


**Next**

Add User to docker group to run docker commands without sudo


sudo usermod -aG docker ${USER}

![10](https://user-images.githubusercontent.com/50223742/94773298-54459980-0370-11eb-9492-818725c33f41.png)


**Next**

run docker container

_docker run -p 3000:3000 vaibhav1108/photosite-web_

![docker running on ec2](https://user-images.githubusercontent.com/50223742/94772514-a5ed2480-036e-11eb-9875-583c5e2b5112.png)

And now in browser use EC2 instance's public IPv4 address combined with port in use to see our photosite-web app running on our EC2 instance

http://13.58.189.183:3000/user

We can see our user page here

![photosite web app running on EC2](https://user-images.githubusercontent.com/50223742/94772636-e482df00-036e-11eb-800c-ae5497c984c0.png)

This is one of the photos page

![photos page on ec2](https://user-images.githubusercontent.com/50223742/94772604-da60e080-036e-11eb-9f8e-348c00154fce.png)
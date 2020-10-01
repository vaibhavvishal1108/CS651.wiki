Docker container

We create a Docker image with Dockerfile and push it to our Docker Hub

**Step 1**

Create Dockerfile

![dockerfile](https://user-images.githubusercontent.com/50223742/94772531-b0a7b980-036e-11eb-8bfb-5a5122607f18.png)

**Step 2**

create docker image with following command

_docker image build -t vaibhav1108/photosite-web ._

![5](https://user-images.githubusercontent.com/50223742/94772403-69b9c400-036e-11eb-901f-32722356293d.png)

**Step 3**

Provision a docker container with the image created via following command

 docker run -p 3000:3000 vaibhav1108/photosite-web

We can see list of images created as below:

![7](https://user-images.githubusercontent.com/50223742/94772436-776f4980-036e-11eb-8771-f3b4075cf49e.png)

**Step 4**

Login to docker and push our Docker image to Docker Hub

_docker login_

![7](https://user-images.githubusercontent.com/50223742/94772436-776f4980-036e-11eb-8771-f3b4075cf49e.png) 

_docker push vaibhav1108/photosite-web_


![8](https://user-images.githubusercontent.com/50223742/94772453-80f8b180-036e-11eb-824c-53fa25ea78e7.png)

Now we can see our docker hub has repository created


![docker hub](https://user-images.githubusercontent.com/50223742/94772494-9c63bc80-036e-11eb-9837-8b2405b95fdc.png)

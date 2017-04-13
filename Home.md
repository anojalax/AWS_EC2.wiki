Welcome to the AWS_EC2 wiki!

create a folder AWS
Open AWS-> EC2 service -> Launch new Instance -> Select Ubuntu Server ->t2.micro -> Launch 
Create a new key pair -> name it ->Download key pair into the AWS folder -> edit type to pem
Open terminal in AWS folder -> **chmod 600 iot.pem**
ssh -i "iot.pem" ubuntu@ec2-45.205.193.143.compute-1.amazonaws.com
> sudo apt-get update
> sudo apt-get upgrade
> Install NodeJS
> sudo apt-get install nodejs
> sudo apt-get install npm'
> sudo npm install n -g'
> sudo n latest'
> sudo ln -s `which nodejs` /usr/bin/node
> sudo apt-get install mosquitto mosquitto-clients


Click on Security groups in aws/ec2. -> inbound -> add 4 new rules
    Custom TCP Rule 3000  0.0.0.0/0
    Custom TCP Rule 8080  0.0.0.0/0
    1883 and 
    1884

Download: hivemq
http://www.jensd.de/apps/mqttfx/1.3.1/

Create a js file

> npm install
> Node index.js

Open 45.205.193.143:3000 in the webrowser
Open mqtt.fx in Application folder
Publish to /hello with mqtt.fx

Create a Backup/Clone:

 Under EC2 -> Click on Images -> AMI ->Give a name -> Generate

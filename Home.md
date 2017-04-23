# Goal
Deploy and run an spring-boot helloworld microservice using packer and terraform.

The roadmap to achieved is:

- Have a helloworld springboot microservice jar that I can use 
- Create a packer image able to run java and has the jar copied on it
- Run that image manually and see if I can reach it in helloworld endpoint
- Do the terraform to create that image and run it
 

# What I did

I created the springboot example aplication simplifying the example found at http://docs.spring.io/spring-boot/docs/current/reference/html/getting-started-first-application.html 
The result of this was to be able to call http://localhost:8080/ and get the hello world 


Now to create the package image I installed packer and did the example

https://www.packer.io/intro/getting-started/build-image.html

I used a script to install java install_java.sh and copy the file using packer provisioners

To run packer use, from the ./packer folder 

./packer build setup_java_and_springboot_jar_example.json 
amazon-ebs output will be in this color.

Interesting was to find how to execute as root following there comendation here 
https://www.packer.io/docs/provisioners/shell.html 

You need to add 

`"echo 'packer' | sudo -S sh -c '{{ .Vars }} {{ .Path }}'"`

Manually you can launch the AMI to see if it works and run the jar directly using

java -jar service.jar

Remember to modify you security group to allow access to port 8080, where the service is running. 

Using terraform to run it




Sites that helped:

https://github.com/innvent/parcelles to see an example of packer develop by someone
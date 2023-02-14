# Deployment
Create a VPS on your service of choice: GCP, Azure, AWS, Linode, Ionos, etc 

L  --> Alma Linux <br /> 
A  --> Nginx  <br /> 
M  --> Apache Spark <br /> 
P  --> Rust  <br /> 


## Server Setup Basic Steps  

### Create User
    user add {username}
    passwd {desired passwd} 
### SSH Key For user 
 From local Linux machine check if you will overwrite existing ssh key <br /> 

     ls -la ~/.ssh 

 Create key with the following command:  <br /> 
       
     ssh-keygen -b 4096


 Copy key to  to VPS with command:  <br /> 
      
     ssh-copy-id {username}@{serverIP}
### Give Users Sudo
    * vim /etc/sudoers
    * Check that wheel group is not commented out 
    * usermod -aG wheel {username} 
### Add a project folder in home directory
     mkdir 'bci-team4'
     chmod -R 755 

 


 
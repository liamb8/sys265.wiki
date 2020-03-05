# Ansible

Using Ansible is a really good way to install many packages like 7zip, Notepad, and Chocolatey. 

To Install Ansible use the follow commands 

`sudo apt-add-repository ppa:ansible/ansible`\
`sudo apt-get update`\
`sudo apt-get install sshpass ansible -y`\
`sudo apt-get install python-pip python-setuptools -y`\
`sudo pip install wheel pywinrm pywinrm[kerberos]`

# SSH Without Password

First to SSH without a password create a RSA key using the command
`ssh-keygen -t rsa -C "sys265"` then copy the public key over to the system you want to ssh without a password using `ssh-copy-id deployer@ansible2-liam`

In order to SSH into an account with no password you need to create a file and put this into it: 
![image](https://user-images.githubusercontent.com/54824405/75996642-29738f80-5ecc-11ea-8b7d-0a370c5a1c78.png)

Then do this: 

![image](https://user-images.githubusercontent.com/54824405/75996722-47d98b00-5ecc-11ea-9f0d-656dc7f68ac9.png)

This would then successfully let you login without a password 


 
In this lab, we worked with Ansible as an automation tool. 
When trying to do passwordless ssh to ansible2 I had an issue where it would not work due to the public key not being found even after sending it through ssh copy. To fix this I used rsync to transfer the RSA key and they modified the sshd config file to point to that file instead of the .ssh path it defaults to. 
https://imgur.com/a/HAYPgAA
https://imgur.com/a/d5N6cHf
To make it so I could run commands with sudo without typing in a password I just created the config file on the controller and then copied it to the other systems using rsync to cut down on the chance of human error.

When doing the windows section of the lab I had an issue with mgmt01 being so slow I opened PowerShell before going to a class and it still had not opened by the time my class was over so I switched to using wks01 and it fixed this issue for the most part but it was still a little bit slow. Another issue I had was I was unable to run the ansible install command on wks01. To fix this issue I ran this command in an admin PowerShell. Set-ExecutionPolicy RemoteSigned.

Here is a [link](https://github.com/cadkinscc/265) to all the files used in this project. 

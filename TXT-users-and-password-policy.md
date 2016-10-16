# Useres, passwords and root access on the TXT

## Out-of-box status of user accounts
By default, the ftcommunity-TXT comes with two relevant users with the user names 'ftc' and 'root'. (A third user - 'ROBOPro' is only included for compatibility reasons and of no further relevance here.)

- user 'ftc'     has no password
- user 'root'     is disabled

## Enabeling the 'root' user
To enable the root user, you have to set a password for the user ftc first; then you're able to set a password for user 'root':

Set a password for user 'ftc':
Log on to the TXT from any Linux console (or using any SSH-client, eg. PuTTY on Windows) as user 'ftc' 
```ssh ftc@192.168.7.2```  
No password will be required.

Within the SSH-Session, i.e. on the TXT:    

1. Set a password for the current user (=ftc)  
     ```passwd ```   
     and follow the instructions  

2. Set a password for the user 'root'  
    ```sudo passwd root ```  

    Attention: You'll first be prompted for a password by _sudo_ - this means you have to enter the password of the current user (ftc) - i.e. the one you just set for 'ftc'

Now you should be able to log in to the TXT as root user as well - e.g. to run updates of the TXT over the air.
Try if it works using
```ssh root@192.168.7.2 ```  
and your new root password.
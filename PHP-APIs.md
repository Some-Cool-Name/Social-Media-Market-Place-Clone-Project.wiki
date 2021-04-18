
## Api Gateway :  https://lamp.ms.wits.ac.za/home/s1851427
This is the base path we use to access all our scripts.

## HOST DETAILS
localhost: 127.0.0.1
username : s1851427
userpass : 78714377
database : d1851427

## db_connection.php
if connection is successful it will return successful connection.
if connection is unsuccessful, it will return message "failed to connect".


## WDAUpdateProfile.php
description: used to update a user's profile details, it updates the tables User_Accounts and Descriptions.
currently, we do not update the user's email.

parameter keys:
$_REQUEST['useremail'] :
$_REQUEST['fullname'] :
$_REQUEST['birthday'] :
$_REQUEST['gender'] :
$_REQUEST['sexuality'] :
$_REQUEST['bio'] :

Use : gateway/WDAUpdateProfile.php
example : https://lamp.ms.wits.ac.za/home/s1851427/WDAUpdateProfile.php?useremail=kagiso@gmail.com&fullname=joss&birthday=13-02-1998&gender=male&sexuality=female&bio=I%20am%20sad%20little%20man

what it returns: Json array object.

[{message:value}]

Query : "UPDATE User_Accounts, Description
  SET User_Accounts.Full_Name = '$fullname',
  User_Accounts.Birthday = '$birthday',
  User_Accounts.Gender = '$gender',
  User_Accounts.Sexuality = '$sexuality',
  Description.Bio = '$bio'
  WHERE User_Accounts.E_mail='$useremail' AND Description.E_mail='$useremail'"; 
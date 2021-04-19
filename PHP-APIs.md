
## Base Route :  https://lamp.ms.wits.ac.za/home/s1851427
This is the base path we use to access all our scripts.

## HOST DETAILS
localhost: 127.0.0.1
<br/>
username : s1851427
<br/>
userpass : 78714377
<br/>
database : d1851427
<br/>

## db_connection.php
if connection is successful it will return successful connection.
<br/>if connection is unsuccessful, it will return message "failed to connect".


## WDAUpdateProfile.php
**description**: used to update a user's profile details, it updates the tables **User_Accounts** and **Descriptions**.
currently, we do not update the user's email.

**parameter keys:**
<br/>
$_REQUEST['useremail'] : email of user whose details you want to update.
<br/>
$_REQUEST['fullname'] : new updated fullname
<br/>
$_REQUEST['birthday'] : new updated birthday
<br/>
$_REQUEST['gender'] : new updated gender
<br/>
$_REQUEST['sexuality'] : new updates sexuality/ attracted to
<br/>
$_REQUEST['bio'] : new updated bio
<br/>
**Use** : baseroute/WDAUpdateProfile.php
<br/>
<br/>
**example** : https://lamp.ms.wits.ac.za/home/s1851427/WDAUpdateProfile.php?useremail=kagiso@gmail.com&fullname=joss&birthday=13-02-1998&gender=male&sexuality=female&bio=I%20am%20sad%20little%20man

<br/>
<br/>
what it returns: JSON array object.

_[{message:value}]_
<br/>
if successfully updated then it returns
<br/>
_[{message: "success"}]_
<br/>
if failed to update, then it returns
<br/>
_[{message: "update failed"}]_
- if the query failed to update for some reason, eg, no details were changed, 
<br/>
_[{message: "some fields are empty"}]_
<br/>
one of the keys is not set.
<br/>
<br/>

`SQL Query : "UPDATE User_Accounts, Description SET `
`User_Accounts.Full_Name = '$fullname',`
`User_Accounts.Birthday = '$birthday',`
  `User_Accounts.Gender = '$gender',`
  `User_Accounts.Sexuality = '$sexuality',`
  `Description.Bio = '$bio'`
  `WHERE User_Accounts.E_mail='$useremail' AND Description.E_mail='$useremail'"; `
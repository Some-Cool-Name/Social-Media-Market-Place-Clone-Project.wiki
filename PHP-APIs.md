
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

<br/>

## WDAgetMatches.php ( Used in App Match Page)
**description**: 
<br/>
used to get the users that our logged_in user has matched with and the number of people that have liked logged_in user's profile.
<br/>
**Parameters**:
<br/>
$_REQUEST['username'] : email of user whose matches and likes you want to get.
<br/>

**Returns**:
<br/>
JSON Object of format :
`{
    success : 1 | 0,
    count : numeric,
    matchedWith : [
      {
        Full_Name:"" , ...
      },
      {
        Full_Name:"" , ...
      }, ...
    ]
}`
<br/>
**sample use**:
<br/>
run url in browser
<br/>
https://lamp.ms.wits.ac.za/home/s1851427/WDAgetMatches.php?username=sam@gmail.com.
<br/>
**sample output**:
<br/>
`{"success":"1",`
   `"count":3,`
   `"matchedWith":[{"Full_Name":"demo","Gender":"Male","Sexuality":"Female","Birthday":"10-05-1993","E_mail":"demo","Location":"Braamfontein","Profile_Picture":"https:\/\/res.cloudinary.com\/dkctv74ue\/image\/upload\/v1620629571\/fcanjezu1uikmbwf58ta.jpg","bio":"demo"},{"Full_Name":"Vhugala Mudau","Gender":"Male","Sexuality":"Female","Birthday":"10-05-1995","E_mail":"demo demo","Location":"Braamfontein","Profile_Picture":"https:\/\/res.cloudinary.com\/dkctv74ue\/image\/upload\/v1620629797\/fctkm5vzd2hyqzdqmyyt.jpg","bio":"this is the change"}]}`
<br/>
## WDAgetFeed.php ( Used in App Feed Page)
**Description**: used to get the profiles of users that our logged_in user may have interest in.
<br/>
**Parameters**:
<br/>
$_REQUEST['username'] : email of user logged_in user
<br/>
**Returns**:
<br/>
JSON Object of format :
`{
 feedProfiles: [{ Full_Name:"" , ... }, {Full_Name:"" , ...}]
}`
<br/>
**Sample use**:
<br/>
run url in browser
<br/>
https://lamp.ms.wits.ac.za/home/s1851427/WDAgetFeed.php?username=sam@gmail.com
<br/>
**Sample output**:
<br/>
`{"feedProfiles":[{"Full_Name":"melissa","Gender":"Male","Sexuality":"Female","Birthday":"20-02-2000","E_mail":"vhugala","Location":"Braamfontein","Profile_Picture":"https:\/\/res.cloudinary.com\/dkctv74ue\/image\/upload\/v1620657692\/bzpzapl5cmu4evkxvkrz.jpg","Bio":"changed","Interest_1":"Football","Interest_2":"Pet","Interest_3":"Food","Interest_4":"Movies","Interest_5":"Reading"},{"Full_Name":"three","Gender":"Male","Sexuality":"Female","Birthday":"20-05-1999","E_mail":"three","Location":"Braamfontein","Profile_Picture":"https:\/\/res.cloudinary.com\/dkctv74ue\/image\/upload\/v1621522811\/nfvtcrbcmtrcr4wubmpj.jpg","Bio":"three","Interest_1":"Movies","Interest_2":"Food","Interest_3":"Football","Interest_4":"Wine","Interest_5":"Art"},{"Full_Name":"five","Gender":"Female","Sexuality":"Female","Birthday":"20-05-1977","E_mail":"five","Location":"Braamfontein","Profile_Picture":"https:\/\/res.cloudinary.com\/dkctv74ue\/image\/upload\/v1621586091\/y9dofzdjvmyeuxl00ay0.jpg","Bio":"ffa","Interest_1":"Reading","Interest_2":"Shopping","Interest_3":"Netflix","Interest_4":"Fashion","Interest_5":"Movies"},{"Full_Name":"Vhugala Mudau","Gender":"Male","Sexuality":"Female","Birthday":"07-05-1999","E_mail":"fg","Location":"Braamfontein","Profile_Picture":"https:\/\/res.cloudinary.com\/dkctv74ue\/image\/upload\/v1620389165\/lzdmvm8hckgepvypezfr.jpg","Bio":"aa","Interest_1":"Movies","Interest_2":"Dancing","Interest_3":"Food","Interest_4":"Reading","Interest_5":"Politics"},{"Full_Name":"aj","Gender":"Male","Sexuality":"Female","Birthday":"23-05-1945","E_mail":"aj","Location":"Braamfontein","Profile_Picture":"https:\/\/res.cloudinary.com\/dkctv74ue\/image\/upload\/v1621747820\/h1ptx4syasnsytnwoxm8.jpg","Bio":"No hook ups.","Interest_1":"Football","Interest_2":"Pet","Interest_3":"Food","Interest_4":"Movies","Interest_5":"Reading"},{"Full_Name":"Vhugala Mudau","Gender":"Male","Sexuality":"Female","Birthday":"24-05-1993","E_mail":"an","Location":"Braamfontein","Profile_Picture":"https:\/\/res.cloudinary.com\/dkctv74ue\/image\/upload\/v1621857418\/ytgf1vpa6pbv8jnzenod.jpg","Bio":"ffaa","Interest_1":"Photography","Interest_2":"Music","Interest_3":"Gardening","Interest_4":"Yoga","Interest_5":"Sport"},{"Full_Name":"Vhugala Mudau","Gender":"Male","Sexuality":"Female","Birthday":"24-05-1984","E_mail":"before","Location":"Braamfontein","Profile_Picture":"https:\/\/res.cloudinary.com\/dkctv74ue\/image\/upload\/v1621854215\/n4ztxqqucxppr1n9cgjl.jpg","Bio":"before ","Interest_1":"Social Media","Interest_2":"Pet Lover","Interest_3":"Foodie","Interest_4":"Board Games","Interest_5":"Netflix"}]}`
<br/>

## WDARejectUser.php ( Used in App Feed Page to reject a user or for swipe left)
**Description**: 
<br/>
used to store the users that logged_in user has rejected.
<br/>
**Parameters**:
<br/>
$_REQUEST['rejectorUsername'] : email of logged_in user
<br/>
$_REQUEST['rejecteeUsername'] : email of user in feed that we reject or swipe left on.
<br/>
**Returns**:
<br/>
JSON Object of format :
`{
 success: 1|0,
 error : [{error description},{error description}]
}`
<br/>
**Sample use**:
<br/>
run url in browser
<br/>
https://lamp.ms.wits.ac.za/home/s1851427/WDARejectUser.php?rejectorUsername=datumza2@gmail.com&rejecteeUsername=datumza3@gmail.com
<br/>
**Sample output**:
<br/>
if it worked without any errors
<br/>
`{
   "success":"1",
    error":[]
  }`
<br/>
<br/>

## WDALikeUser.php ( Used in App Feed Page to like a user or for swipe right)
**Description**: 
<br/>
used to store the users that logged_in user has liked, it also checks if the person you like has liked you, if so, then it will add them in match.
<br/>
**Parameters**:
<br/>
$_REQUEST['likerUsername'] : email of logged_in user
<br/>
$_REQUEST['likeeUsername'] : email of user in feed that we like or swipe right on.
<br/>

**Returns**:
<br/>
JSON Object of format :
`{
 success: 1|0,
 error : [{error description},{error description}]
}`
<br/>
<br/>
**Sample use**:
<br/>
run url in browser
<br/>
https://lamp.ms.wits.ac.za/home/s1851427/WDALikeUser.php/?likerUsername=fg&likeeUsername=gg
<br/>
**Sample output**:
<br/>
if it worked without any errors
<br/>
`{
   "success":"1",
    "error":[]
  }`
<br/>
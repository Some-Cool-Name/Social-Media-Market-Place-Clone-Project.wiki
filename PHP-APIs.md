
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
`{"feedProfiles":[{"Full_Name":"five","Gender":"Female","Sexuality":"Female","Birthday":"20-05-1977","E_mail":"five","Location":"Braamfontein","Profile_Picture":"https:\/\/res.cloudinary.com\/dkctv74ue\/image\/upload\/v1621586091\/y9dofzdjvmyeuxl00ay0.jpg","Bio":"ffa","Interest_1":"Reading","Interest_2":"Shopping","Interest_3":"Netflix","Interest_4":"Fashion","Interest_5":"Movies"},{"Full_Name":"Vhugala Mudau","Gender":"Female","Sexuality":"Male","Birthday":"15-05-1991","E_mail":"ki","Location":"Braamfontein","Profile_Picture":"https:\/\/res.cloudinary.com\/dkctv74ue\/image\/upload\/v1621106180\/umsoct2htancjkqckbnj.jpg","Bio":"jjf","Interest_1":"Pet","Interest_2":"Yoga","Interest_3":"Wine","Interest_4":"Movies","Interest_5":"Reading"},{"Full_Name":"likes","Gender":"Female","Sexuality":"Female","Birthday":"24-05-1995","E_mail":"likes","Location":"Braamfontein","Profile_Picture":"https:\/\/res.cloudinary.com\/dkctv74ue\/image\/upload\/v1621814774\/w2xrfhkurdnheskqr8e8.jpg","Bio":"faa","Interest_1":"Movies","Interest_2":"Dancing","Interest_3":"Fashion","Interest_4":"Art","Interest_5":"Board Games"},{"Full_Name":"Vhugala Mudau","Gender":"Female","Sexuality":"Male","Birthday":"20-05-2001","E_mail":"lol","Location":"Braamfontein","Profile_Picture":"https:\/\/res.cloudinary.com\/dkctv74ue\/image\/upload\/v1621547698\/eg8a5rc0kcw0q4pp2srp.jpg","Bio":"fff","Interest_1":"Movies","Interest_2":"Dancing","Interest_3":"Board Games","Interest_4":"Wine","Interest_5":"Food"},{"Full_Name":"likkle nwana","Gender":"Female","Sexuality":"Male","Birthday":"09-04-2001","E_mail":"meli","Location":"Braamfontein","Profile_Picture":"https:\/\/res.cloudinary.com\/dkctv74ue\/image\/upload\/v1620387366\/fwg850qqi6iwjncopxpc.jpg","Bio":"ahhhh meh","Interest_1":"Football","Interest_2":"Pet","Interest_3":"Food","Interest_4":"Movies","Interest_5":"Reading"},{"Full_Name":"faa","Gender":"Female","Sexuality":"Female","Birthday":"10-05-1998","E_mail":"q","Location":"Braamfontein","Profile_Picture":"https:\/\/res.cloudinary.com\/dkctv74ue\/image\/upload\/v1620601632\/lyztsnbrejqjplm2eh6v.jpg","Bio":"qq","Interest_1":"Movies","Interest_2":"Art","Interest_3":"Board Games","Interest_4":"Wine","Interest_5":"Food"},{"Full_Name":"tr","Gender":"Female","Sexuality":"Female","Birthday":"21-05-1996","E_mail":"qw","Location":"Braamfontein","Profile_Picture":"https:\/\/res.cloudinary.com\/dkctv74ue\/image\/upload\/v1621548487\/fz3w1a5lkjfixszdb0o3.jpg","Bio":"fff","Interest_1":"Football","Interest_2":"Food","Interest_3":"Movies","Interest_4":"Pet","Interest_5":"Yoga"},{"Full_Name":"thando","Gender":"Female","Sexuality":"Female","Birthday":"24-05-1994","E_mail":"thando","Location":"Braamfontein","Profile_Picture":"https:\/\/res.cloudinary.com\/dkctv74ue\/image\/upload\/v1621854415\/nyoz2yq8zrotymjgtrwr.jpg","Bio":"aaa","Interest_1":"Photography","Interest_2":"Music","Interest_3":"Yoga","Interest_4":"Gardening","Interest_5":"Social Media"},{"Full_Name":"Vhugala Mudau","Gender":"Female","Sexuality":"Male","Birthday":"19-05-1998","E_mail":"ty","Location":"Braamfontein","Profile_Picture":"https:\/\/res.cloudinary.com\/dkctv74ue\/image\/upload\/v1621440717\/tobtchxdpvgd9troyoc0.jpg","Bio":"faaa","Interest_1":"Football","Interest_2":"Pet","Interest_3":"Food","Interest_4":"Movies","Interest_5":"Reading"}]}`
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
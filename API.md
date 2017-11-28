Welcome to the skirmish wiki!

Sign up


Method:
POST 


Endpoint url:
/api/public/sign-up 


Headers:
Content-Type: application/json


Request body:
{
   "email":"test@example.com",
   "password":"testpass",
   "passwordConfirm":"testpass",
   "firstName":"First",
   "lastName":"Last"
}


Success response body:
{
   "message":"Success, check your email",
   "success":true
}


Login


Method:
POST 


Endpoint url:
/api/public/login?remember-me-param=true 


Headers:
Content-Type: application/json


Request body:
{
   "email":"test@example.com",
   "password":"testpass"
}
Success response body:
{
   "firstName":"First",
   "lastName":"Last",
   "email":"test@example.com",
   "enabled":true,
   "expired":false,
   "anonymous":false,
   "banned":false,
   "message":"Success",
   "userPermission":null,
   "roles":{
          "ROLE_USER":true
   }
}


Change password


Method:
POST 


Endpoint url:
/api/public/change-password 


Headers:
Content-Type: application/json


Request body:
{
   "oldPassword":"newpass",
   "password":"newpass",
   "passwordConfirm":"newpass"
}


Success response body:
{
   "message":"Please, confirm password change via email.",
   "success":true
}


Is authenticated


Method:
GET 


Endpoint url:
/api/public/is-authenticated 


Request body:
none


Success response body:
{
   "firstName":"First",
   "lastName":"Last",
   "email":"test@example.com",
   "enabled":true,
   "expired":false,
   "anonymous":false,
   "banned":false,
   "message":"Success",
   "roles":{
          "ROLE_USER":true
   }
}


Logout


Method:
GET 


Endpoint url:
/api/public/logout 


Request body:
none
 
Success response body:


True
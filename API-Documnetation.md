# API 1: Register a user

### Type: POST Request

This API takes the details of the user trying to sign up and stores them in the SQL database. Each user signing up is assigned a unique ID, his password is converted to hash for safety and then stored in SQL.

### URL http://localhost:8081/api/register

![image](https://user-images.githubusercontent.com/44058062/164349885-7a59084c-1594-43f4-ab05-caf12e840d82.png)

### Sample POST body: 

![image](https://user-images.githubusercontent.com/44058062/164351368-26f43c13-7074-4d9f-ba58-ceb699f91b04.png)

### Return body: 

![image](https://user-images.githubusercontent.com/44058062/164351560-084b50dc-5bdc-4363-9721-86b99279c453.png)

# API 2: Register a user

### Type: POST Request

This API takes checks the email-id and password input by the user against the values stored on the SQL database. If the values are verified, meaning that the user has an account and has entered the correct password, then it takes them to the next page else it shows that the email or password is incorrect.

### URL: http://localhost:8081/api/login

![image](https://user-images.githubusercontent.com/44058062/164354338-14cd0820-b4e7-4785-b2f3-31a9ca38088d.png)

### Sample POST body: 

![image](https://user-images.githubusercontent.com/44058062/164354479-17dc3975-1c3b-41c0-b556-a19db80f64d5.png)

### Return body: 

![image](https://user-images.githubusercontent.com/44058062/164354511-35b28d6c-5358-42a9-a4b8-20934ff65a0c.png)


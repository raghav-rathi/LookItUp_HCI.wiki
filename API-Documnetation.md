# Api 1: Register a user

### Type: POST Request

This API takes the details of the user trying to sign up and stores them in the SQL database. Each user signing up is assigned a unique ID, his password is converted to hash for safety and then stored in SQL.

![image](https://user-images.githubusercontent.com/44058062/164349885-7a59084c-1594-43f4-ab05-caf12e840d82.png)

### URL http://localhost:8081/api/register

Sample POST body: 

![image](https://user-images.githubusercontent.com/44058062/164351368-26f43c13-7074-4d9f-ba58-ceb699f91b04.png)

Return body: 

![image](https://user-images.githubusercontent.com/44058062/164351560-084b50dc-5bdc-4363-9721-86b99279c453.png)

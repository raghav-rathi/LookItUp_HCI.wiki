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

# API 3: Register a user

### Type: GET Request

This API checks to see if the user is currently logged in. If a user is logged in right now it will return the user details such as email, user-id, etc. Also creates a cookie for the current user.

### URL: http://localhost:8081/api/user

![image](https://user-images.githubusercontent.com/44058062/164355528-fbcfc86a-2106-4581-8700-5e1dea6f3ad4.png)

### Sample Query params: 

![image](https://user-images.githubusercontent.com/44058062/164355795-36afa626-1fac-4dfa-b3d7-c06485f7a3aa.png)

### Return body: 

![image](https://user-images.githubusercontent.com/44058062/164355826-a3a441d1-dad2-4401-af85-8eec35c7b098.png)

# API 4: Logs out a user
### Type: GET Request

This API logs-out the currently signed-in user, and deletes all the locally stored data such as cookies. 

### URL: http://localhost:8081/api/user

![image](https://user-images.githubusercontent.com/44058062/164357940-2469796f-822b-4c04-bf58-400066b31ac1.png)

### Sample Query params: 

![image](https://user-images.githubusercontent.com/44058062/164358565-3091bdac-3c08-41d0-9f27-46f3a6026c0c.png)

### Return body: 

![image](https://user-images.githubusercontent.com/44058062/164358597-386f2314-ed74-42e8-8d4c-1e0235e70a81.png)

# API 5: Logs out a user
### Type: POST Request

This API takes an image as input and then processes it using fuzzy-matching and OCR. First, the text from the image is identified using OCR, then the list of ingredients is identified. After this step, ingredients are selected one by one and compared against the database using fuzzy matching. The list of ingredients from the database is fetched using queries and mySQL. Once  a match is found, that ingredient along with its rating and description is returned. 

### URL: http://localhost:3000/scanner

![image](https://user-images.githubusercontent.com/44058062/164371965-9ad958f1-fad9-486f-9df1-e661e35d3491.png)

### Sample POST body:
 
![trialocr4](https://user-images.githubusercontent.com/44058062/164372091-caeca30a-1d8f-4287-9e5e-f92ba0ce2d7a.jpg)

### Return body: 

![image](https://user-images.githubusercontent.com/44058062/164372178-901a8642-9688-4cd7-9802-386ceb51ffc8.png)

# API 6: Health
### Type: GET Request

This API checks if the backend is running and the HTTP service has been started. 

### URL: http://localhost:3000/health

![image](https://user-images.githubusercontent.com/44058062/164374238-8fc5724c-66f0-4a48-8672-366f88133cdf.png)
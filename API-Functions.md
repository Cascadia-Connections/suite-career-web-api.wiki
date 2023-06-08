## GET Requests

**Get All Instances of an Entity from the Database:**  
`GET https://api/suitecareerapi/{entity-name}s`

**Example:**  
<img width="1150" alt="Screen Shot 2023-06-05 at 9 17 14 PM" src="https://github.com/Cascadia-Connections/suite-career-web-api/assets/102691814/9b42d828-c835-4f45-b713-ce88c45da649">


**Get One Instance of a Model from the Database by ID:**  
`GET https://api/suitecareerapi/{entity-name}s/{id}`

**Example:**  
<img width="1104" alt="Screen Shot 2023-06-08 at 1 03 08 AM" src="https://github.com/Cascadia-Connections/suite-career-web-api/assets/102691814/4b6437c4-52d9-418b-bcda-7316a4fb1d38">



**Get All Sessions of a User by User ID:**  
`GET https://api/suitecareerapi/sessions/user/{id}`

**Example:**  
<img width="1151" alt="Screen Shot 2023-06-05 at 9 19 34 PM" src="https://github.com/Cascadia-Connections/suite-career-web-api/assets/102691814/c76dc5c3-3278-4543-b532-be481616b204">


**Get All Questions of an Interview by Interview ID:**  
`GET https://api/suitecareerapi/questions/interview/{id}`

**Example:**  
<img width="1151" alt="Screen Shot 2023-06-05 at 9 18 28 PM" src="https://github.com/Cascadia-Connections/suite-career-web-api/assets/102691814/f046cfb9-a547-453d-991b-64366168090f">


**Get All Responses to a Question by Question ID:**  
`GET https://api/suitecareerapi/responses/question/{id}`

**Example:**  
<img width="1152" alt="Screen Shot 2023-06-05 at 9 19 07 PM" src="https://github.com/Cascadia-Connections/suite-career-web-api/assets/102691814/a845641c-9283-4c3e-8694-26cc1f3f000a">


## POST Requests

**Create a New Entity:**  
`POST https://api/suitecareerapi/{entity-name}`  
In the body, use JSON to assign properties to the entity.

**Example:**  
<img width="1152" alt="Screen Shot 2023-06-05 at 9 20 52 PM" src="https://github.com/Cascadia-Connections/suite-career-web-api/assets/102691814/38f8c6af-db20-4094-94ca-70c4147105e2">

## UPDATE Requests

**Update an Existing Entity:**  
`PUT https://api/suitecareerapi/{entity-name}/{id}`

In the body, use JSON to describe properties that need to be changed. One property must be the id number of the entity being changed and must match the id number in the request.

**Example:**  
<img width="1104" alt="Screen Shot 2023-06-08 at 1 09 36 AM" src="https://github.com/Cascadia-Connections/suite-career-web-api/assets/102691814/9e318f8d-47e4-4690-b593-b8ab191e4194">

## DELETE Requests

**Delete an Existing Entity:**  
`DELETE https://api/suitecareerapi/{entity-name}/{id}`

**Example:**  
<img width="1103" alt="Screen Shot 2023-06-08 at 1 12 10 AM" src="https://github.com/Cascadia-Connections/suite-career-web-api/assets/102691814/538ed851-5467-47ec-97cb-a2f83fd01328">

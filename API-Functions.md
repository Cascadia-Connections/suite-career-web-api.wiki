## GET Requests

**Get All Instances of an Entity from the Database:**  
`GET https://api/suitecareerapi/{entity-name}s`

**Example:**  
<img width="1150" alt="Screen Shot 2023-06-05 at 9 17 14 PM" src="https://github.com/Cascadia-Connections/suite-career-web-api/assets/102691814/9b42d828-c835-4f45-b713-ce88c45da649">


**Get One Instance of a Model from the Database by ID:**  
`GET https://api/suitecareerapi/{entity-name}s/{id}`

**Example:**  
<img width="1151" alt="Screen Shot 2023-06-05 at 9 18 28 PM" src="https://github.com/Cascadia-Connections/suite-career-web-api/assets/102691814/66f5ff80-2430-4595-87a6-4d881845acd5">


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

## GET Requests

**Get All Instances of an Entity from the Database:**  
`GET https://api/suitecareerapi/{entity-name}s`

**Get One Instance of a Model from the Database by ID:**  
`GET https://api/suitecareerapi/{entity-name}s/{id}`

**Get All Sessions of a User by User ID:**  
`GET https://api/suitecareerapi/sessions/user/{id}`

**Get All Questions of an Interview by Interview ID:**  
`GET https://api/suitecareerapi/questions/interview/{id}`

**Get All Responses to a Question by Question ID:**  
`GET https://api/suitecareerapi/responses/question/{id}`

## POST Requests

**Create a New Entity:**  
`POST https://api/suitecareerapi/{entity-name}`  
In the body, use JSON to assign properties to the entity.  
**Example:**  
<img width="1152" alt="Screen Shot 2023-06-05 at 9 20 52 PM" src="https://github.com/Cascadia-Connections/suite-career-web-api/assets/102691814/38f8c6af-db20-4094-94ca-70c4147105e2">

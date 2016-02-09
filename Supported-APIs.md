### Supported API Requests

All the response of these APIs are in `JSON` format. Since we implement the features that change the state or the process of the application, we use `POST`, `PUT` and `DELETE` request in this application.

`Request #1: POST /user`

Creates a new user and returns the newly created person.

`Request #2: PUT /user/{uId}`

Updates the personal information of the user identified by {uId}.

`Request #3: DELETE /user/{uId}`

Deletes the user identified by {uId}.

`Request #4: POST /user/{uId}/{measureType}`

Saves a new value for the {measureType} of user identified by {uId} and archive the old value in the history.

`Request #5: PUT /user/{uId}/{measureType}/{hmhId}`

Updates value for the {measureType} of user identified by {uId} and health measure history with id {hmhId} .

`Request #6: DELETE /user/{uId}/{measureType}/{hmhId}`

Deletes the health measure history with id {hmhId} of user with id {uId}.

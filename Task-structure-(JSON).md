## Task structure(JSON)

The tasks managed by Lets Do It are represented as JSON documents in MongoDB, which have the following structure:

```javascript
{
  "_id": String (MongoDB ObjectID),
  "title": String,
  "description": String,
  "registrationDate": String (dd/MM/yyyy : hh:mm),
  "done": boolean (default is false),
  "deadline": String (dd/MM/yyyy : hh:mm),
  "comments": String
}
```
The previous structure is the result from the `HTTP GET` request.
For `HTTP POST`, the fields `_id`, `done` and `registrationDate` are not neccessary. 
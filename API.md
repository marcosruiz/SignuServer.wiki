# API REST

## Users  management


General schema for responses
```
{
    "code" : {type: Number, required: true},
    "message" : {type: String, required: true},
    "data" : {type: Object}
}
```

- 1000 <= code : Error
- 0 < code < 1000 : Success

***

### POST /api/users/signup
- Sing up a user and return his info

#### Description
- Create a new user into our database and send an email to him/her

#### URL params
<none>

#### Data params
```
{
    username : {type: String},
    password : {type: String, required: true},
    password2 : {type: String, required: true},
    email: {type: String, required: true},
    name: {type: String},
    lastname: {type: String}
}
```

#### Response (success)
```
{
    username: {type: String, unique: true},
    email: {type: String, required: true, unique: true},
    name: {type: String},
    lastname: {type: String},
    last_edition_date: {type:Date},
    creation_date: {type: Date, default: Date.now()},
    related_people : [{user_id: {type : ObjectId}}],
    pdfs_to_sign : [{pdf_id : {type : ObjectId}}],
    pdfs_signed : [{pdf_id : {type : ObjectId}}],
    pdfs_owned : [{pdf_id : {type : ObjectId}}]
}
```

#### Response (error)
- 400 Bad Request
```
{
    error: {type: Number},
    message: {type: String}
}
```

***

### POST /api/users/tempsignup
- Sing up a temporal user and return his info

#### Description
- Create a user in our database (this user has no password). If in 48 hours this user still has no password this user will be deleted. When you create a temporal user an email is sended to inform that this user should be singed up in 48 hours.

#### Input body form
```
{
    email: {type: String}
}
```

#### Response (success)
```
{
    email: {type: String, required: true, unique: true},
    related_people : [{user_id: {type : ObjectId}}],
    pdfs_to_sign : [{pdf_id : {type : ObjectId}}],
    pdfs_signed : [{pdf_id : {type : ObjectId}}],
    pdfs_owned : [{pdf_id : {type : ObjectId}}]
}
```

***

### POST /api/users/login
- Login a user

#### Description
- Check user email and password in our database and return his info and a new session

#### Input body form
```
{
    email: {type: String, required: true},
    password: {type: String, required: true}
}
```
##### Example
#### Response
```
{
    username: {type: String, unique: true},
    email: {type: String, required: true, unique: true},
    name: {type: String},
    lastname: {type: String},
    last_edition_date: {type:Date},
    creation_date: {type: Date, default: Date.now()},
    related_people : [{user_id: {type : ObjectId}}],
    pdfs_to_sign : [{pdf_id : {type : ObjectId}}],
    pdfs_signed : [{pdf_id : {type : ObjectId}}],
    pdfs_owned : [{pdf_id : {type : ObjectId}}]
}
```
and a session id
##### Example

***

### POST /api/users/logout
- Log out as user
#### Description
- It ends the actual session (delete it)
- You need to have a started session
#### Input body form
```
```
#### Response
{
message: "Logged out correctly",
}

##### Example

***

### GET /api/users/info
- Get info of logged user
- You need to have a started session
#### Description
#### Input body form
##### Example
#### Response
##### Example

***

### DELETE /api/users
- Delete the logged user
- You need to have a started session
#### Description
#### Input body form
##### Example
#### Response
##### Example

***

### PUT /api/users
- Edit the logged user
- You need to have a started session
#### Description
#### Input body form
##### Example
#### Response
##### Example

***

## Pdfs management
- You need to have a started session to use any of this endpoints

### POST /api/pdfs
- Upload a PDF document to sign
- Send an email to all his pendant signers as notification

### DELETE /api/pdfs/:id
- Delete a PDF docuement

### PUT /api/pdfs/:id
- Add a sign to a PDF docuement

### GET /api/pdfs/:id
- Download PDF

### POST /api/pdfs/iamgoingtosign/:id
- Get 10 minutes to send a PUT /api/pdfs/:id

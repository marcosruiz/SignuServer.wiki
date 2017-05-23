# API REST

## Users  management

***

### POST /api/users/signup
- Sing up a user and return his info

#### Description
- Create a new user into our database

#### Input body form
```
username : {type: String}
password : {type: String, required: true}
password2 : {type: String, required: true}
email: {type: String, required: true}
name: {type: String}
lastname: {type: String}
```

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

***

### POST /api/users/tempsignup
- Sing up a temporal user and return his info

#### Description
- Create a user in our database (this user has no password). If in 48 hours this temporal user does not have a password this user will be deleted. When you create a temporal user a email is sended to inform that this user should be singed up in 48 hours.

#### Input body form
```
email: {type: String}
```

#### Response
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
- Check user credentials and starts a new session

#### Description
#### Input body form
##### Example
#### Response
##### Example

***

### POST /api/users/logout
- It ends the actual session
- You need to have a started session
#### Description
#### Input body form
##### Example
#### Response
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

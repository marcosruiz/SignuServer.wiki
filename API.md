# API REST

## Users  management

### POST /api/users/signup
- Sing up a user and return his info

### POST /api/users/tempsignup
- Sing up a temporal user (this user will be deleted in 24 hours)

### POST /api/users/login
- Check user credentials and starts a new session

### POST /api/users/logout
- It ends the actual session
- You need to have a started session

### GET /api/users/info
- Get info of logged user
- You need to have a started session

### DELETE /api/users
- Delete the logged user
- You need to have a started session

### PUT /api/users
- Edit the logged user
- You need to have a started session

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

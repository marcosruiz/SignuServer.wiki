# Database

## Collection users
~~~
{
    username: {type: String, unique: true},
    password: {type: String},
    email: {type: String, required: true, unique: true},
    name: {type: String},
    lastname: {type: String},
    last_edition_date: {type:Date},
    creation_date: {type: Date},
    related_people : [{user_id: {type: ObjectId}}],
    pdfs_to_sign : [{pdf_id : {type : ObjectId}}]
}
~~~


## Collection pdfs

~~~
{
    original_name_pdf: {type: String},
    creator_id: {type: ObjectId},
    is_completely_signed: {type: Boolean},
    someone_is_signing: {type: Boolean}, // this could be a Date
    id_user_signing: {type: ObjectId},
    signers : [{signer_id: {type: ObjectId}, is_signed: {type: Boolean}, signature_date: {type: Date}}]
}
~~~
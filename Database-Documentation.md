##Simple documentation about the database schema for Yabs


###Books
- title_id : integer
- barcode : text
- condition : text
- created_at : datetime
- updated_at : datetime
- notes : text
- availability : boolean

###Cards
- uid : integer
- expiration_date : datetime
- status : text
- created_at : datetime
- updated_at : datetime
- user_id : integer


  - uid
  - google_token
  - name
  - photo_path
- Roles
  - title
- Role belongs to User


### Barcode UID

- Barcode 

The Barcode exists of a UID of 10 Numbers 

Ex `18-37623845` 

![](https://i.imgur.com/GTFFXDY.gif)

In this the first two Numbers are the year which it was created and the 8 last digits are the last digits of the users Google-Token

## Simple documentation about the database schema for Yabs


### Books
- title_id : integer
- barcode : text
- condition : text
- created_at : datetime
- updated_at : datetime
- notes : text
- availability : boolean

### Cards
- uid : integer
- expiration_date : datetime
- status : text
- created_at : datetime
- updated_at : datetime
- user_id : integer

### Loans 
- loaned_by_id : integer
- lent_by_id : integer
- created_at : datetime
- updated_at : datetime

### Responsebilities
- subject_id : integer
- user_id : integer
- created_at : datetime
- updated_at : datetime

### Reviews
- score : integer
- review : text
- created_at : datetime
- updated_at : datetime
- user_id : text
- title_id : integer

### Users
- uid : bigint
- name : text
- email : text
- klass : text
- role : integer
- google_token : text
- photo_path : text
- created_at : datetime
- updated_at : datetime

### Barcode UID
- Barcode 

The Barcode exists of a UID of 10 Numbers 

Ex `18-37623845` 

![](https://i.imgur.com/GTFFXDY.gif)

In this the first two Numbers are the year which it was created and the 8 last digits are the last digits of the users Google-Token

## Simple documentation about the database schema for Yabs


### Books table
- title_id : integer
- barcode : text
- condition : text
- created_at : datetime
- updated_at : datetime
- notes : text
- availability : boolean
_- [barcode] : unique index_
_- [title_id] : index_

### Cards table
- uid : integer
- expiration_date : datetime
- status : text
- created_at : datetime
- updated_at : datetime
- user_id : integer
_- [uid] : unique index_
_- [user_id] : index_

### Loans table
- loaned_by_id : integer
- lent_by_id : integer
- created_at : datetime
- updated_at : datetime

### Responsebilities table
- subject_id : integer
- user_id : integer
- created_at : datetime
- updated_at : datetime

### Reviews table
- score : integer
- review : text
- created_at : datetime
- updated_at : datetime
- user_id : text
- title_id : integer

### Subjects table
- name : text
- created_at : datetime
- updated_at : datetime

### Titles table
- name : text
- isbn : text
- cost : integer
- title_type : text
- created_at : datetime
- updated_at : datetime
- description : text
- authors : text
- cover : text
- page_count : decimal
- published_date : text
- subject_id : integer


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

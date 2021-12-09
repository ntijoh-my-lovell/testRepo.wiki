## Simple documentation about the database schema for Yabs

### ER Diagram for database
![erd yabs](https://cdn.discordapp.com/attachments/496272973402210336/918439564853518346/erd-yabs.png)
-----
### Books table
- title_id : integer
- barcode : text
- condition : text
- created_at : datetime
- updated_at : datetime
- notes : text
- availability : boolean

- [barcode] : unique index
- [title_id] : index

------
### Cards table
- uid : integer
- expiration_date : datetime
- status : text
- created_at : datetime
- updated_at : datetime
- user_id : integer

- [uid] : unique index
- [user_id] : index

------
### Loans table
- loaned_by_id : integer
- lent_by_id : integer
- book_id : text
- returned_at : date
- created_at : datetime
- updated_at : datetime

- [book_id] : index
- [loaned_by_id] : index
- [lent_by_id] : index

------
### Responsebilities table
- subject_id : integer
- user_id : integer
- created_at : datetime
- updated_at : datetime

- [subject_id] : index 
- [user_id] : index

------
### Reviews table
- score : integer
- review : text
- created_at : datetime
- updated_at : datetime
- user_id : text
- title_id : integer

- [title_id] : index 
- [user_id] : index

------
### Subjects table
- name : text
- created_at : datetime
- updated_at : datetime

------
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

- [subject_id] : index 

------
### Users table
- uid : bigint
- name : text
- email : text
- klass : text
- role : integer
- google_token : text
- photo_path : text
- created_at : datetime
- updated_at : datetime

- [uid] : unique index

-----
### Barcode UID
- Barcode 

The Barcode exists of a UID of 10 Numbers 

Ex `18-37623845` 

![](https://i.imgur.com/GTFFXDY.gif)

In this the first two Numbers are the year which it was created and the 8 last digits are the last digits of the users Google-Token

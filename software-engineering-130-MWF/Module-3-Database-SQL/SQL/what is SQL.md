# what is sql ?
1. sql is stands for sturucture queary language 
2. sql is lamnguade that can be used to creat database and table structure 
3. sql is case insenstive language


**EXAMPLE**
-INSERT | Insert| insert

4. sql provides some quary or some sql command to creat database and table structuer
5. sql query are some types they are ...

- DDL (data definition language )
- DML (data manupulation language)
- DQL (data query language)
- TCL (transaction control language )

6. sql is a language its not a database 
7. my sql ia an data base 

# difference b/w MySQL and SQL

|     MYSQL             |         SQL        |
|-----------------------|--------------------|
|This is database       | This is a language |
|This is case-senstive  | This is a case-insenstive |
|This stored information| This is create structures|
 # types of sql query 
 - DDL (data defination language )

1. DDL stamndes for data definitions language 
2. DDL is used to creat database and tables structures
3. DDL creat a database and tables structures  with colunms and rows  
4. DDL creat and update and rename all structuer of database and tables   
5. DDL is used to removed or empty all data from tables 
6. DDL is used to add| remove | modify | change any colunm name in table  



**Example of DDL query**
- create 
- alter
- remname 
- truncate
- drop 
- change

# how to creat a database ?

1. database stored an info 
2. database is not any language 
3. here we used my sql database 

**syntax**

```  
create database databasename;

```  
**examples**

```
create database flipkdbapp;
or 
create database meesho;

```
# how to creat table in database 

1. table provieds colunm and rows 
2. tables also proviedes field and data 
3. tables contaie n and stored data in front of counm and rows 

**syntax**

```
create table tablename(

id datatype(size) primary key auto_increment,
columname datatype(size),
.
.
.
.
.
columnname datatype(size)

);

```

**examples**

```
create table users(
uid int primary key AUTO_INCREMENT,
uname varchar(200),
email varchar(200),
password varchar(200),
gender varchar(255),
hobby varchar(255),
address varchar(200)

)

or 

create table country
(
cid int auto_increment primary key,
countryname varchar(255),
added_date  date  
)
or

create table products(
pid int AUTO_INCREMENT PRIMARY key,
pname varchar(255), 
pimage blob, 
qty int,
oldprice float,
newprice float, 
description text,
addeddate date
)

or

create table tbl_reviews (
rid int AUTO_INCREMENT primary key,
name varchar(255),
email varchar(255),
mobile bigint,
subject varchar(255),
rating enum("*","**","***","****","*****"),
comment text
)

```
# table data type , size and description

1. int :   take integer values and default size is (10)
2. float : take a decimal values and its size is default 
3. money : take int values like money 
4. enum :  enumerated values accept just like multiple choice 
5. bigInt : accept big integer values default size is (20)
6. char : accept character only size is (0-255)
7. varchar : accept character and numeric value  size is (0-255)
8. date : accept date formate 
9. datetime: accept date & time 
10. blob : accept a photo or file 
11. text : accept long text size 
 
# alter :

1. alter is used to change | update | add | remove any columns from tables 
2. alter is used to modify column name 
3. alter is also used to add new columns in table 
4. alter is also used to removed any column from table 


**query of Ater**

```
alter table users add lastname varchar(200) after uname;
or
alter table users add country varchar(200);
or
alter table users change uname  firstname varchar(255);
or 
alter table users drop hobby;

```
# rename : 

**change your table name**

1. rename is used to rename any table or change any table name 

```
rename table country to tbl_country
or
rename table users to tbl_users
or
rename table products to tbl_producs

```

# truncate :

1. truncate is used to removed all data from tables 
2. truncate is empty data from tables 
3. truncate can not removed one data its removed all data from table 
4. after truncate we never rollback our data 

**examples**

```
truncate table tbl_country
or
truncate table tbl_users
or
truncate table tbl_products

```

# drop : 

1. drop is used to delete database 
2. drop is also used to delete table
3. after drop we neve
4. drop is delete data and structure both 

# change :

1. change is a keyword 
2. change is used to change a colunm name using alter 


```
alter table tbl_producs CHANGE addeddate addeddate_time datetime;

```

**examples of drop**

```
drop database meesho;
or
drop table tbl_country
or 
drop table tbl_products

```

- DML (data manipulation  language)
- DQL (data query language)
- TCL (transactional control  language)



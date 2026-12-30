# qustion 
Write 'school_data.sql' in 'school_db' that inserts 8 students (roll numbers 1 to 8, fictional names, classes 9A and 9B, Indian cities and emails) with one multi-row INSERT and 5 subjects (Maths, Science, English, Hindi, Social Science, each out of 100) with another, ending with SELECT * queries to show both tables. Hint: If you missed Session 2, first run 'school_setup.sql'. A multi-row insert lists several (...) groups separated by commas. Constraint: Use only two INSERT statements for these 13 rows. 
# solution
QUERY
```
CREAT TABLE SCHOOL_DATA(
 roll_no INT PRIMARY KEY,
 names VARHAR (200)
 class varhar (200)
 subject  VARHAR (200)
 marks  VARHAR (200)
 cities VARHAR (200)
 email VARHAR (200)
 );

```
![alt text](image-2.png)
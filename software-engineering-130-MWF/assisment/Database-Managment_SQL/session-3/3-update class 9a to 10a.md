# question 
Write UPDATE statements that promote every student of class 9A to 10A, correct one student's city, and add 5 grace marks to one marks row, each followed by a SELECT showing the result. Hint: Workbench's Safe Updates mode refuses an UPDATE whose WHERE does not use a key column (Error 1175); filter on the primary key or switch Safe Updates off in the SQL Editor preferences. Constraint: Every UPDATE must have a WHERE clause.
# solution
- QUEARY
```
update school_data set class='10A' where roll_no=4 etc...

```
# screen short 
![alt text](image-3.png)
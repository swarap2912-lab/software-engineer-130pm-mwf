# questions
Insert 20 rows into marks, giving each of students 1 to 5 marks in subjects 1 to 4, with marks_obtained between 35 and 98, naming the columns in the INSERT so marks_id is left to AUTO_INCREMENT. Hint: INSERT INTO marks (roll_no, subject_id, marks_obtained) VALUES (...) skips marks_id, so MySQL numbers it for you. Constraint: Subject 5 must receive no marks.
# solution
QUERY
```
insert into school_data values(null,9,'9A','yogesh@gmail.com','rajkot','Science',89),
(null,10,'9B','ruru@gmail.com','ahemdabad','Math',100)

```
# screenshort
![alt text](image-3.png)
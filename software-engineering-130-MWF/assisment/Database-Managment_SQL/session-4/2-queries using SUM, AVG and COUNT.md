# question 
Add queries using SUM, AVG and COUNT: the total marks of roll number 1, the average marks of 
subject 1, and the number of students in class 10A, each result with a readable alias. Hint: ROUND(AVG(marks_obtained), 2) trims the average to two decimals. Constraint: Use no subqueries.

# solution
query
```
SELECT SUM(marks) AS total_marks
FROM school_data
WHERE roll_no = 1;
![alt text](image-6.png)   ( the total marks of roll number 1)
```

```
SELECT ROUND(AVG(marks), 2) AS average_marks
FROM school_data
WHERE subject_id = 1;
![alt text](image-7.png)   (the average marks of subject 1)
```

```
SELECT COUNT(*) AS total_students
FROM school_data
WHERE class = '10A';

![alt text](image-8.png)   ( number of students in class 10A)

```
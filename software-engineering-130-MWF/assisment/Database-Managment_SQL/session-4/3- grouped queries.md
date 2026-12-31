# question
Add grouped queries: the average marks per subject_id, the total marks per roll_no sorted highest first, and the number of marks rows per subject, each with aliases. Hint: Every column in SELECT that is not inside SUM, AVG or COUNT must also appear in GROUP BY, or MySQL refuses the query.

# solution 
- query and screenshort
```
SELECT subject, AVG(marks) AS average_marks
FROM school_data
GROUP BY subject;
![alt text](image-9.png) (the average marks per subject_id)
```
```
SELECT roll_no, SUM(marks) AS total_marks
FROM school_data
GROUP BY roll_no
ORDER BY total_marks DESC;
![alt text](image-10.png)|
                         |-(total marks per roll_no sorted highest first)
![alt text](image-11.png)|
```
```
SELECT subject, COUNT(*) AS number_of_marks
FROM school_data
GROUP BY subject;
![alt text](image-12.png)  (number of marks rows per subject)
```

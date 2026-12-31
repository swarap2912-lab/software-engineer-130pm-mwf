# question 
Write 'school_queries.sql' in 'school_db' with four SELECT queries on your data: students of class 10A sorted by name, marks of 80 or more sorted highest first, the three highest marks using LIMIT, and all student names with the column shown as student_name. Hint: If you missed Session 3, first make sure students and marks contain rows. ORDER BY marks_obtained DESC puts the highest first. Constraint: Use a column alias in at least two queries.
# solution 
- query and screenshort
```
```
- 1. Students of class 10A
SELECT * FROM school_data
WHERE class = '10A'
ORDER BY name ASC;
![alt text](image.png)   (10A sorted names)
```
```
- 2. Marks of 80 or more
SELECT * FROM school_data
WHERE marks_obtained >= 80
ORDER BY marks_obtained DESC;
![alt text](image-2.png)  (marks of 80 or more sorted highest)
```
```
- 3. Three highest marks
SELECT * FROM school_data
ORDER BY marks_obtained DESC
LIMIT 3;
![alt text](image-3.png)  ( the three highest marks using LIMIT)
```
```
- 4. All student names with alias
SELECT names AS student_name
FROM school_data;
![alt text](image-4.png)|
                        |-(all student names with the column shown as student_name)
![alt text](image-5.png)|
```

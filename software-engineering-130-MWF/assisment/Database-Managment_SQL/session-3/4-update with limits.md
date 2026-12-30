# qustions
Finish by adding one duplicate marks row on purpose and removing it with DELETE ... LIMIT 1, then deleting one student's marks rows and then that student, using SELECT * FROM marks LIMIT 5 to show the first five rows before and after; push 'school_data.sql' to 'sql-lab'. Hint: Delete a student's marks before the student, so no marks row is left pointing at a missing roll number. Constraint: Every DELETE must have a WHERE clause.
# solution 
- QUEARY
```
delete from school_data order by roll_no limit 1;
or 
select * from school_data limit 5; 

```
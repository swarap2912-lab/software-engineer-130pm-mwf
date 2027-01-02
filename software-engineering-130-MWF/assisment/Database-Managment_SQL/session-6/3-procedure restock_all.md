# question 

Write a procedure restock_all(IN p_amount INT) that adds p_amount to the stock of every item by looping with a counter from 1 to 6 (WHILE, or LOOP with LEAVE), then call it with 25 and show menu_items. Hint: A LOOP never ends by itself; give it a label, as in my_loop: LOOP ... LEAVE my_loop; ... END LOOP my_loop; Constraint: Update one item per pass; do not use a single UPDATE for all rows.
# solution 
query and screenshort 
```
DROP PROCEDURE IF EXISTS restock_all;

DELIMITER $$

CREATE PROCEDURE restock_all(IN p_amount INT)
BEGIN
    DECLARE counter INT DEFAULT 1;

    my_loop: LOOP

        UPDATE menu_items
        SET stock = stock + p_amount
        WHERE item_id = counter;

        SET counter = counter + 1;

        IF counter > 6 THEN
            LEAVE my_loop;
        END IF;

    END LOOP my_loop;

END $$

DELIMITER ;
![alt text](image-4.png)
```
```
![alt text](image-5.png)
```
```
SELECT * FROM menu_items;
![alt text](image-6.png)
```
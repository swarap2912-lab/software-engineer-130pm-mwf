# question 
Write a stored procedure show_item_status(IN p_item_id INT) in 'canteen_procedures.sql' that reads the item's stock into a variable with SELECT ... INTO and then prints 'Out of stock' for 0, 'Low stock' below 20, or 'In stock', using IF, ELSEIF and ELSE; set items 1, 2 and 3 to stock 0, 10 and 50 and call it for each. Hint: Wrap the procedure in DELIMITER $$ ... $$ and then DELIMITER ; so Workbench does not end it at the first semicolon. Constraint: Declare every variable with DECLARE; use no @ variables inside the procedure

# solution 
query and screenshort
```

USE canteen_db;

-- Remove old procedure if it exists
DROP PROCEDURE IF EXISTS show_item_status;

DELIMITER $$

CREATE PROCEDURE show_item_status(IN p_item_id INT)
BEGIN
    DECLARE v_stock INT;

    -- Get stock of the selected item
    SELECT stock INTO v_stock
    FROM menu_items
    WHERE item_id = p_item_id;

    -- Check stock status
    IF v_stock = 0 THEN
        SELECT 'Out of stock' AS item_status;

    ELSEIF v_stock < 20 THEN
        SELECT 'Low stock' AS item_status;

    ELSE
        SELECT 'In stock' AS item_status;

    END IF;

END $$

DELIMITER ;

-- Update stock values
UPDATE menu_items SET stock = 0 WHERE item_id = 1;
UPDATE menu_items SET stock = 10 WHERE item_id = 2;
UPDATE menu_items SET stock = 50 WHERE item_id = 3;

-- Call procedure for each item
CALL show_item_status(1);
CALL show_item_status(2);
CALL show_item_status(3);


![alt text](image-3.png)
```
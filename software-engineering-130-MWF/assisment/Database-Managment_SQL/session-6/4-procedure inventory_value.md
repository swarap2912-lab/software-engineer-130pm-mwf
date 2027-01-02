# question
Finish with a procedure inventory_value(OUT p_total DECIMAL(10,2)) that uses a cursor over menu_items to add price times stock into the total, ending the loop with a CONTINUE HANDLER FOR NOT FOUND; call it, show @total, and show that SELECT SUM(price * stock) gives the same number. Then push 'canteen_db' to 'sql-lab'. Hint: Declare variables first, then the cursor, then the handler; MySQL rejects any other order.
# solution 
query and screenshort
```

USE canteen_db;

DROP PROCEDURE IF EXISTS inventory_value;

DELIMITER $$

CREATE PROCEDURE inventory_value(
    OUT p_total DECIMAL(10,2)
)
BEGIN
    -- 1. Declare variables first
    DECLARE v_done INT DEFAULT 0;
    DECLARE v_price DECIMAL(10,2);
    DECLARE v_stock INT;

    -- 2. Declare cursor
    DECLARE item_cursor CURSOR FOR
        SELECT price, stock FROM menu_items;

    -- 3. Declare handler
    DECLARE CONTINUE HANDLER FOR NOT FOUND
        SET v_done = 1;

    -- Start total at zero
    SET p_total = 0;

    -- Open cursor
    OPEN item_cursor;

    -- Read items one by one
    read_loop: LOOP

        FETCH item_cursor INTO v_price, v_stock;

        IF v_done = 1 THEN
            LEAVE read_loop;
        END IF;

        SET p_total = p_total + (v_price * v_stock);

    END LOOP read_loop;

    -- Close cursor
    CLOSE item_cursor;

END $$

DELIMITER ;
![alt text](image-7.png)

```
```
CALL inventory_value(@total);
![alt text](image-8.png)

```
```
SELECT @total;
![alt text](image-9.png)
```
```
SELECT SUM(price * stock) AS inventory_total
FROM menu_items;
 ![alt text](image-10.png)
```
# question 
Write 'canteen_setup.sql' in a new folder named 'canteen_db' that creates a database canteen_db with a table menu_items (item_id primary key, item_name, price,stock) and a table orders (order_id AUTO_INCREMENT primary key, item_id, quantity, order_date DATE) whose item_id is a foreign key to menu_items, then inserts 6 fictional canteen items with prices from ₹10 to ₹80 and stock from 20 to 100. Hint: Begin with DROP DATABASE IF EXISTS canteen_db; so you can re-run the whole script. Constraint: Create menu_items before orders.
# solution 
query and screenshort
```
create canteen_db;
```
```
CREATE TABLE menu_items (
    item_id INT PRIMARY KEY,
    item_name VARCHAR(50),
    price DECIMAL(6,2),
    stock INT
);
![alt text](image-1.png)
```
```
INSERT INTO menu_items
(item_id, item_name, price, stock)
VALUES
(1, 'Veg Sandwich', 40, 50),
(2, 'Cheese Burger', 70, 30),
(3, 'Samosa', 15, 100),
(4, 'Cold Coffee', 60, 40),
(5, 'French Fries', 50, 60),
(6, 'Chocolate Muffin', 80, 20);

![alt text](image-2.png)
```
CREATE TABLE orders (
    order_id INT AUTO_INCREMENT PRIMARY KEY,
    item_id INT,
    quantity INT,
    order_date DATE,

    FOREIGN KEY (item_id)
    REFERENCES menu_items(item_id)
);
![alt text](image.png)
```

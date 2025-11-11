<!-- Question 1 is :- Write SQL queries to create a table Hotels with:
- hotel_id INT (Primary Key)
- hotel_name VARCHAR(60) (Unique)
- city VARCHAR(40)
- rooms_available INT (Not Null) 

answer is :- CREATE TABLE Hotels (
    hotel_id INT PRIMARY KEY,
    hotel_name VARCHAR(60) UNIQUE,
    city VARCHAR(40),
    rooms_available INT NOT NULL
);
 

 Question 2 is :- Write SQL queries for the following operations on the Hotels table

 1.Insert two hotels
 answer :- INSERT INTO Hotels (hotel_id, hotel_name, city, rooms_available)
VALUES (1, 'Taj Hotel', 'Mumbai', 50),
       (2, 'Ridham Inn', 'Ahmedabad', 30);


2.Update the number of available rooms
Answer :- UPDATE Hotels
SET rooms_available = 40
WHERE hotel_id = 2;


3.Delete a hotel using hotel_id
Answer :- DELETE FROM Hotels
WHERE hotel_id = 1;


4.Calculate the total number of rooms available (SUM)
Answer :- SELECT SUM(rooms_available) AS Total_Rooms
FROM Hotels;


5.Calculate the average rooms available (AVG)
Answer :- SELECT AVG(rooms_available) AS Average_Rooms
FROM Hotels; -->



## **Question 1**
**Write SQL queries to create a table `Hotels` with:**
- `hotel_id` INT (**Primary Key**)  
- `hotel_name` VARCHAR(60) (**Unique**)  
- `city` VARCHAR(40)  
- `rooms_available` INT (**Not Null**)  

###  *Answer*
```sql
CREATE TABLE Hotels (
    hotel_id INT PRIMARY KEY,
    hotel_name VARCHAR(60) UNIQUE,
    city VARCHAR(40),
    rooms_available INT NOT NULL
);
```

## Question 2: Table Operations

Write SQL queries for the following operations on the `Hotels` table.

**1. Insert two hotels**

**Answer:**

```sql
INSERT INTO Hotels (hotel_id, hotel_name, city, rooms_available) VALUES (1, 'Taj Hotel', 'Mumbai', 50), (2, 'Ridham Inn', 'Ahmedabad', 30);
```

**2. Update the number of available rooms**

**Answer:**
```sql
UPDATE Hotels 
SET rooms_available = 40 
WHERE hotel_id = 2;
```

**3. Delete a hotel using hotel_id**

**Answer:**
```sql
DELETE FROM Hotels WHERE hotel_id = 1;
```

**4. Calculate the total number of rooms available (SUM)**

**Answer:**
```sql
SELECT SUM(rooms_available) AS Total_Rooms FROM Hotels;
```

**5. Calculate the average rooms available (AVG)**

**Answer:**
```sql
SELECT AVG(rooms_available) AS Average_Rooms
FROM Hotels;
```
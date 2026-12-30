# Writing Basic SQL SELECT Statements

## Objective
This project practices the basic SELECT statement on a bookstore database with BOOKS, CUSTOMERS, ORDERS, ORDERITEMS, PUBLISHER, and AUTHOR tables. Each problem asks for a specific set of columns, filters, or headings. SELECT is the most common command for reading data, so writing these queries correctly is the first step toward retrieving the right information from any database.

## Skills Learned
- Retrieving all columns or selected columns from a table with SELECT and FROM
- Renaming output columns with AS aliases, including headings with spaces
- Removing duplicate values with DISTINCT
- Combining columns into one output value with the || operator
- Calculating a new value, such as an item total, from two columns
- Reviewing query results and column names against the assignment's requirements

## Tools Used
- Oracle Live SQL (the SQL environment named in the assignment; my screenshots were taken in Oracle FreeSQL)
- Microsoft Word (used to collect the screenshots and solutions)
- ChatGPT (named in the assignment as an optional learning aid)
- Claude (AI tool I used as a learning helper for syntax errors)

## Steps

### Part 1: Querying the BOOKS Table
I wrote the first three queries against the BOOKS table. Problem 1 displays every column in the table. Problem 2 displays only the TITLE column. Problem 3 displays the title and publication date, with the PUBDATE column renamed to Publication Date in the output.

![Ref 1: Result of selecting all columns from books, showing ISBN, TITLE, and PUBDATE in the BOOKS table.](images/ref1.png)
*Ref 1: Result of selecting all columns from books, showing ISBN, TITLE, and PUBDATE in the BOOKS table.*

![Ref 2: Sysdate and the name query, which shows the current date and the name Siddartha Shakya.](images/ref2.png)
*Ref 2: Sysdate and the name query, which shows the current date and the name Siddartha Shakya.*

![Ref 3: Result of SELECT title FROM books, which lists only the title of each book.](images/ref3.png)
*Ref 3: Result of SELECT title FROM books, which lists only the title of each book.*

![Ref 4: Sysdate and the name query, which shows the current date and the name Siddartha Shakya.](images/ref4.png)
*Ref 4: Sysdate and the name query, which shows the current date and the name Siddartha Shakya.*

![Ref 5: Result of SELECT title, pubdate AS "Publication Date" FROM books, with the Publication Date heading.](images/ref5.png)
*Ref 5: Result of SELECT title, pubdate AS "Publication Date" FROM books, with the Publication Date heading.*

![Ref 6: Sysdate and the name query, which shows the current date and the name Siddartha Shakya.](images/ref6.png)
*Ref 6: Sysdate and the name query, which shows the current date and the name Siddartha Shakya.*

### Part 2: Querying the CUSTOMERS and PUBLISHER Tables
Problem 4 lists the customer number, city, and state for each customer. Problem 5 lists the publisher name, the contact person, and the phone number, with the contact column renamed to Contact Person in the results.

![Ref 7: Result of SELECT CUSTOMER#, CITY, STATE FROM customers, showing the customer number, city, and state for each customer.](images/ref7.png)
*Ref 7: Result of SELECT CUSTOMER#, CITY, STATE FROM customers, showing the customer number, city, and state for each customer.*

![Ref 8: Sysdate and the name query, which shows the current date and the name Siddartha Shakya.](images/ref8.png)
*Ref 8: Sysdate and the name query, which shows the current date and the name Siddartha Shakya.*

![Ref 9: Result of SELECT name, contact AS "Contact Person", phone FROM publisher, with the Contact Person heading.](images/ref9.png)
*Ref 9: Result of SELECT name, contact AS "Contact Person", phone FROM publisher, with the Contact Person heading.*

![Ref 10: Sysdate and the name query, which shows the current date and the name Siddartha Shakya.](images/ref10.png)
*Ref 10: Sysdate and the name query, which shows the current date and the name Siddartha Shakya.*

### Part 3: Removing Duplicates with DISTINCT
Problem 6 lists each book category in the inventory only once. Problem 7 lists each customer number that appears in the ORDERS table only once. Using DISTINCT removed repeated values from both lists.

![Ref 11: Result of SELECT DISTINCT category FROM books, which lists each category once.](images/ref11.png)
*Ref 11: Result of SELECT DISTINCT category FROM books, which lists each category once.*

![Ref 12: Sysdate and the name query, which shows the current date and the name Siddartha Shakya.](images/ref12.png)
*Ref 12: Sysdate and the name query, which shows the current date and the name Siddartha Shakya.*

![Ref 13: Result of SELECT DISTINCT CUSTOMER# FROM orders, which lists each customer number once.](images/ref13.png)
*Ref 13: Result of SELECT DISTINCT CUSTOMER# FROM orders, which lists each customer number once.*

![Ref 14: Sysdate and the name query, which shows the current date and the name Siddartha Shakya.](images/ref14.png)
*Ref 14: Sysdate and the name query, which shows the current date and the name Siddartha Shakya.*

### Part 4: Reordering Columns, Combining Names, and Calculating Totals
Problem 8 lists the category first, followed by the title. Problem 9 combines the last name and first name into one Author column, separated by a comma and a space. Problem 10 lists all order item columns and adds an Item Total column that multiplies Quantity by PAIDEACH.

![Ref 15: Result of SELECT category, title FROM books, with the category listed first.](images/ref15.png)
*Ref 15: Result of SELECT category, title FROM books, with the category listed first.*

![Ref 16: Sysdate and the name query, which shows the current date and the name Siddartha Shakya.](images/ref16.png)
*Ref 16: Sysdate and the name query, which shows the current date and the name Siddartha Shakya.*

![Ref 17: Result of SELECT lname || ', ' || fname AS "Author" FROM author, which shows names such as SMITH, SAM.](images/ref17.png)
*Ref 17: Result of SELECT lname || ', ' || fname AS "Author" FROM author, which shows names such as SMITH, SAM.*

![Ref 18: Sysdate and the name query, which shows the current date and the name Siddartha Shakya.](images/ref18.png)
*Ref 18: Sysdate and the name query, which shows the current date and the name Siddartha Shakya.*

![Ref 19: Result of selecting all order item columns plus an Item Total column that multiplies quantity by paideach.](images/ref19.png)
*Ref 19: Result of selecting all order item columns plus an Item Total column that multiplies quantity by paideach.*

![Ref 20: Sysdate and the name query, which shows the current date and the name Siddartha Shakya.](images/ref20.png)
*Ref 20: Sysdate and the name query, which shows the current date and the name Siddartha Shakya.*

### Part 5: Reflection on Using AI
I used Claude as a learning helper. It was most useful when I got a syntax error, since it pointed to the exact part of the statement that caused it, such as a missing comma or semicolon. I tested every suggestion in Oracle Live SQL and kept a change only when the output matched the problem. Some suggestions used column names that were not in my tables, so I checked the table structure myself. Next time, I would give the AI my table and column names at the start.

## What is Sequence in MySQL?

* Arrangement of Integer values in an Ascending Value.
* Sequence is used in database because many applications require each row in table to contain a unique value and also provides easy way to generate them.
* We can simply define a column as AUTO_INCREMENT which should be a primary key column.


## Example:
Create Table Employee (

   emp_id INT AUTO_INCREMENT,

   emp_name VARCHAR (20) NOT NULL,

   age INT NOT NULL,

   address CHAR (25),

   salary DECIMAL (18, 2),

   PRIMARY KEY (emp_id)
);



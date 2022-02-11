CREATE TABLE employee
(id INTEGER PRIMARY KEY, 
name VARCHAR(50),
birthday DATE,
email VARCHAR(100));


insert into employee (id, name, birthday, email) values (1, 'Carree', '1922-08-18', 'coneill0@oaic.gov.au');

...
...

UPDATE employee
SET	name = 'Yahya',
	birthday = '1998-07-07',
	email = 'yahyademir822@gmail.com'
WHERE id > 45
RETURNING *;


DELETE FROM employee
WHERE id >45
RETURNING *;



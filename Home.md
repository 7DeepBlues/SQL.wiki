Welcome to the SQL wiki!

-- create
CREATE TABLE employee (
  firstname varchar(20),
  lastname varchar(20),
  age int,
  salary int,
  location varchar(20)
);

-- insert
INSERT INTO employee VALUES ('sachin','sharma',28,10000,'bangalore');
INSERT INTO employee VALUES ('shane','warne',30,20000,'bangalore');
INSERT INTO employee VALUES ('rohit','sharma',32,30000,'hyderabad');
INSERT INTO employee VALUES ('shikhar','dhawan',32,25000,'hyderabad');
INSERT INTO employee VALUES ('rahul','dravid',31,20000,'bangalore');
INSERT INTO employee VALUES ('saurabh','ganguly',32,15000,'pune');
INSERT INTO employee VALUES ('kapil','dev',34,10000,'pune');
-- fetch 
-- select location, count(*),avg(salary) from employee group by location;
-- select firstname,lastname,employee.location,temptable.total,temptable.average from employee join (select location, count(*) as total,avg(salary) as average from employee group by location) temptable where employee.location = temptable.location;
-- select firstname,lastname,location,count(location) over (partition by location) as total, avg(salary) over (partition by location) as average from employee;
-- select * from (select firstname,lastname,salary,location, row_number() over (order by salary desc) as rownum from employee) temptable where rownum = 5;
-- select firstname,lastname,row_number() over (partition by location order by salary desc) from employee;
-- partition by and order by can coexist
-- select * from (select firstname, lastname, row_number() over (partition by location order by salary desc) as rowno from employee) temptable where rowno = 1;
select firstname,lastname,salary , row_number() over (order by salary desc) from employee;
select firstname,lastname,salary,rank() over (order by salary desc) from employee;
select firstname,lastname,salary,dense_rank() over (order by salary desc) from employee;
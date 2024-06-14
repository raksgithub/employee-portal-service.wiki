IP: `GET name`

OP: "Avdhesh"

`GET age` 
"20"
127.0.0.1:6379> GET phone 
(nil)
127.0.0.1:6379> SET phone "9278578091"
OK
127.0.0.1:6379> GET phone 
"9278578091"
127.0.0.1:6379> HSET employee name "Rohan" age 25 department "HR" salary 50000 joiningDate "02/06/2021" 
(integer) 5
127.0.0.1:6379> HGET employee 
(error) ERR wrong number of arguments for 'hget' command
127.0.0.1:6379> HGET employee name
"Rohan"
127.0.0.1:6379> HGET employee salary
"50000"
127.0.0.1:6379> HGET employee age
"25"
127.0.0.1:6379> HGET employee department 
"HR"
127.0.0.1:6379> DEL employee
(integer) 1
127.0.0.1:6379> GET employee name 
(error) ERR wrong number of arguments for 'get' command
127.0.0.1:6379> HGET employee name 
(nil)
127.0.0.1:6379> HSET employee:1 name "Rohan" age 25 department "HR" salary 50000 joiningDate "02/06/2021"
(integer) 5
127.0.0.1:6379> HGET employee:1 name
"Rohan"
127.0.0.1:6379> HGET employee:1 salary
"50000"
127.0.0.1:6379> HGET employee:1 department
"HR"
127.0.0.1:6379> 
127.0.0.1:6379> HGETALL employee:1
 1) "name"
 2) "Rohan"
 3) "age"
 4) "25"
 5) "department"
 6) "HR"
 7) "salary"
 8) "50000"
 9) "joiningDate"
10) "02/06/2021"
127.0.0.1:6379> SCAN 0 MATCH "employee:*" COUNT 100
1) "0"
2) 1) "employee:1"
127.0.0.1:6379> GETSET message hello
(nil)
127.0.0.1:6379> GET message
"hello"
127.0.0.1:6379> GETSET message "helloworld"
"hello"
127.0.0.1:6379> GET message
"helloworld"
127.0.0.1:6379> MGET name:1 "Rohan" name:2 "Shyam" name:3 "Krishan"
1) (nil)
2) (nil)
3) (nil)
4) (nil)
5) (nil)
6) (nil)
127.0.0.1:6379> MGET name:1 "Rohan" name:2 "Shyam" name:3 "Krishan"
1) (nil)
2) (nil)
3) (nil)
4) (nil)
5) (nil)
6) (nil)
127.0.0.1:6379> MGET name:1 "Rohan" name:2 "Shyam" name:3 "Krishan"
1) (nil)
2) (nil)
3) (nil)
4) (nil)
5) (nil)
6) (nil)
127.0.0.1:6379> MSET name:1 "Rohan" name:2 "Shyam" name:3 "Krishan"
OK
127.0.0.1:6379> MGET name:1 name:2 name:3
1) "Rohan"
2) "Shyam"
3) "Krishan"
127.0.0.1:6379> SET total_visits 0
OK
127.0.0.1:6379> GET total_visits 
"0"
127.0.0.1:6379> INCR total_visits
(integer) 1
127.0.0.1:6379> INCR total_visits
(integer) 2
127.0.0.1:6379> INCR total_visits
(integer) 3
127.0.0.1:6379> INCR total_visits
(integer) 4
127.0.0.1:6379> INCRBY total_visits 10
(integer) 14
127.0.0.1:6379> GET total_visits 
"14"
127.0.0.1:6379> GET name 
"Avdhesh"
127.0.0.1:6379> SUBSTR name 0 5
"Avdhes"
127.0.0.1:6379> SETRANGE numbers 0 100
(integer) 3
127.0.0.1:6379> numbers 
(error) ERR unknown command `numbers`, with args beginning with: 
127.0.0.1:6379> GET numbers 
"100"
127.0.0.1:6379> GETRANGE numbers 0 50
"100"
127.0.0.1:6379> GETRANGE name 0 3
"Avdh"
127.0.0.1:6379> GETRANGE name 0 5 
"Avdhes"
127.0.0.1:6379> GETRANGE name -1 -7
""
127.0.0.1:6379> GETRANGE name -7 -1
"Avdhesh"
127.0.0.1:6379> SUBSTR name -7 -1 
"Avdhesh"
127.0.0.1:6379> JSON.SET name '"Rohan"'
(error) ERR unknown command `JSON.SET`, with args beginning with: `name`, `"Rohan"`, 
127.0.0.1:6379> JSON.GET name 
(error) ERR unknown command `JSON.GET`, with args beginning with: `name`, 
127.0.0.1:6379> GET employee:1
(error) WRONGTYPE Operation against a key holding the wrong kind of value
127.0.0.1:6379> HGET employee:1
(error) ERR wrong number of arguments for 'hget' command
127.0.0.1:6379> HGETALL employee:1
 1) "name"
 2) "Rohan"
 3) "age"
 4) "25"
 5) "department"
 6) "HR"
 7) "salary"
 8) "50000"
 9) "joiningDate"
10) "02/06/2021"
127.0.0.1:6379> HGETALL employee:2
(empty array)
127.0.0.1:6379> HSET employee:2 name "Shyam" age 26 department "Engineering" salary 60000 joiningDate "06/08/2020"
(integer) 5
127.0.0.1:6379> HGETALL employee:2
 1) "name"
 2) "Shyam"
 3) "age"
 4) "26"
 5) "department"
 6) "Engineering"
 7) "salary"
 8) "60000"
 9) "joiningDate"
10) "06/08/2020"
127.0.0.1:6379> SCAN 0 MATCH employee:* COUNT 10
1) "7"
2) 1) "employee:1"
   2) "employee:2"
127.0.0.1:6379> LPUSH employees employee:1
(integer) 1
127.0.0.1:6379> RPUSH employees employee:2
(integer) 2
127.0.0.1:6379> GET employees 
(error) WRONGTYPE Operation against a key holding the wrong kind of value
127.0.0.1:6379> LLEN employees 
(integer) 2
127.0.0.1:6379> LRANGE employees 0 -1
1) "employee:1"
2) "employee:2"
127.0.0.1:6379> RPUSH bikes:repairs bike:1 bike:2 bike:3 bike:4 bike:5
(integer) 5
127.0.0.1:6379> LRANGE bikes:repairs 0 -1
1) "bike:1"
2) "bike:2"
3) "bike:3"
4) "bike:4"
5) "bike:5"
127.0.0.1:6379> LRANGE bikes:repairs -1 0
(empty array)
127.0.0.1:6379> LTRIM bikes:repairs 0 2
OK
127.0.0.1:6379> LRANGE bikes:repairs -1 0
(empty array)
127.0.0.1:6379> LRANGE bikes:repairs 0 -1
1) "bike:1"
2) "bike:2"
3) "bike:3"

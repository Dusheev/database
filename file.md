mysql> CREATE DATABASE library_db;
Query OK, 1 row affected (0.01 sec)

mysql> USE library_db;
Database changed
mysql> CREATE TABLE books(id int primary key, book_title varchar(200), book_published_year int, book_category varchar(100), book_author varchar(200));
Query OK, 0 rows affected (0.01 sec)

mysql> insert into books values (1, "Dogs", 1992, "drama", "Aktan");
Query OK, 1 row affected (0.00 sec)

mysql> insert into books values (2, "Tuples", 1935, "comedy", "Asan");
Query OK, 1 row affected (0.00 sec)

mysql> insert into books values (3, "Flowers", 1956, "fantasy", "Aibek");
Query OK, 1 row affected (0.00 sec)

mysql> select * from books;
+----+------------+---------------------+---------------+-------------+
| id | book_title | book_published_year | book_category | book_author |
+----+------------+---------------------+---------------+-------------+
|  1 | Dogs       |                1992 | drama         | Aktan       |
|  2 | Tuples     |                1935 | comedy        | Asan        |
|  3 | Flowers    |                1956 | fantasy       | Aibek       |
+----+------------+---------------------+---------------+-------------+
3 rows in set (0.00 sec)

mysql> update books set book_published_year = 2005 where book_author = "Aktan";
Query OK, 1 row affected (0.00 sec)
Rows matched: 1  Changed: 1  Warnings: 0

mysql> select * from books;
+----+------------+---------------------+---------------+-------------+
| id | book_title | book_published_year | book_category | book_author |
+----+------------+---------------------+---------------+-------------+
|  1 | Dogs       |                2005 | drama         | Aktan       |
|  2 | Tuples     |                1935 | comedy        | Asan        |
|  3 | Flowers    |                1956 | fantasy       | Aibek       |
+----+------------+---------------------+---------------+-------------+
3 rows in set (0.00 sec)


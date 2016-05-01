<pre>
mysql> show tables;
+-------------------------+
| Tables_in_EventStoreTMP |
+-------------------------+
| FileID                  |
| FileType                |
| GraphPath               |
| KeyFile                 |
| Location                |
| OrphanFileID            |
| PathDepend              |
| RunUID                  |
| SpecificVersion         |
| SpecificVersionComment  |
| Version                 |
+-------------------------+

mysql> describe FileID;
+----------+---------------------+------+-----+---------+----------------+
| Field    | Type                | Null | Key | Default | Extra          |
+----------+---------------------+------+-----+---------+----------------+
| fileid   | bigint(20) unsigned | NO   | PRI | NULL    | auto_increment |
| fileName | text                | YES  |     | NULL    |                |
| typeid   | int(10) unsigned    | YES  |     | NULL    |                |
+----------+---------------------+------+-----+---------+----------------+
3 rows in set (0.00 sec)

mysql> describe FileType;
+-------------+------------------+------+-----+---------+----------------+
| Field       | Type             | Null | Key | Default | Extra          |
+-------------+------------------+------+-----+---------+----------------+
| id          | int(10) unsigned | NO   | PRI | NULL    | auto_increment |
| type        | varchar(8)       | NO   |     | NULL    |                |
| description | text             | YES  |     | NULL    |                |
+-------------+------------------+------+-----+---------+----------------+
3 rows in set (0.00 sec)

mysql> describe GraphPath;
+---------+------------------+------+-----+---------+-------+
| Field   | Type             | Null | Key | Default | Extra |
+---------+------------------+------+-----+---------+-------+
| graphid | int(10) unsigned | NO   | PRI | NULL    |       |
| svid    | int(10) unsigned | NO   |     | NULL    |       |
+---------+------------------+------+-----+---------+-------+
2 rows in set (0.00 sec)

mysql> describe KeyFile;
+-----------+---------------------+------+-----+---------+-------+
| Field     | Type                | Null | Key | Default | Extra |
+-----------+---------------------+------+-----+---------+-------+
| graphid   | int(10) unsigned    | NO   | PRI | NULL    |       |
| view      | varchar(255)        | NO   | PRI | NULL    |       |
| run       | int(10) unsigned    | NO   | PRI | NULL    |       |
| uid       | bigint(20) unsigned | NO   | PRI | NULL    |       |
| keyFileId | int(10) unsigned    | NO   |     | NULL    |       |
+-----------+---------------------+------+-----+---------+-------+
5 rows in set (0.00 sec)

mysql> describe Location ;
+----------------+---------------------+------+-----+---------+----------------+
| Field          | Type                | Null | Key | Default | Extra          |
+----------------+---------------------+------+-----+---------+----------------+
| id             | bigint(20) unsigned | NO   | PRI | NULL    | auto_increment |
| graphid        | int(10) unsigned    | NO   | MUL | NULL    |                |
| run            | int(10) unsigned    | NO   |     | NULL    |                |
| uid            | bigint(20) unsigned | NO   |     | NULL    |                |
| locationFileId | int(10) unsigned    | NO   |     | NULL    |                |
+----------------+---------------------+------+-----+---------+----------------+
5 rows in set (0.00 sec)

mysql> describe OrphanFileID;
+----------+---------------------+------+-----+---------+-------+
| Field    | Type                | Null | Key | Default | Extra |
+----------+---------------------+------+-----+---------+-------+
| id       | bigint(20) unsigned | NO   | PRI | NULL    |       |
| dateTime | datetime            | YES  |     | NULL    |       |
| user     | varchar(8)          | NO   |     | NULL    |       |
+----------+---------------------+------+-----+---------+-------+
3 rows in set (0.00 sec)

mysql> describe PathDepend;
+----------+------------------+------+-----+---------+-------+
| Field    | Type             | Null | Key | Default | Extra |
+----------+------------------+------+-----+---------+-------+
| parentId | int(10) unsigned | YES  |     | NULL    |       |
| childId  | int(10) unsigned | NO   |     | NULL    |       |
+----------+------------------+------+-----+---------+-------+
2 rows in set (0.00 sec)

mysql> describe RunUID;
+-------+---------------------+------+-----+---------+-------+
| Field | Type                | Null | Key | Default | Extra |
+-------+---------------------+------+-----+---------+-------+
| run   | int(10) unsigned    | NO   |     | NULL    |       |
| uid   | bigint(20) unsigned | NO   |     | NULL    |       |
+-------+---------------------+------+-----+---------+-------+
2 rows in set (0.00 sec)

mysql> decribe SpecificVersion;
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MariaDB server version for the right syntax to use near 'decribe SpecificVersion' at line 1
mysql> describe SpecificVersion;
+--------+------------------+------+-----+---------+-------+
| Field  | Type             | Null | Key | Default | Extra |
+--------+------------------+------+-----+---------+-------+
| svName | varchar(255)     | NO   | PRI | NULL    |       |
| svid   | int(10) unsigned | NO   |     | NULL    |       |
+--------+------------------+------+-----+---------+-------+
2 rows in set (0.00 sec)

mysql> describe SpecificVersionComment;
+-------------+------------------+------+-----+---------+----------------+
| Field       | Type             | Null | Key | Default | Extra          |
+-------------+------------------+------+-----+---------+----------------+
| id          | int(10) unsigned | NO   | PRI | NULL    | auto_increment |
| svid        | int(10) unsigned | NO   |     | NULL    |                |
| CommentDate | int(10) unsigned | YES  |     | NULL    |                |
| Comment     | text             | YES  |     | NULL    |                |
+-------------+------------------+------+-----+---------+----------------+
4 rows in set (0.00 sec)

mysql> describe Version;
+--------------+---------------------+------+-----+---------+----------------+
| Field        | Type                | Null | Key | Default | Extra          |
+--------------+---------------------+------+-----+---------+----------------+
| id           | bigint(20) unsigned | NO   | PRI | NULL    | auto_increment |
| grade        | varchar(255)        | NO   |     | NULL    |                |
| timeStamp    | int(10) unsigned    | NO   |     | NULL    |                |
| minRunNumber | int(10) unsigned    | NO   |     | NULL    |                |
| maxRunNumber | int(10) unsigned    | NO   |     | NULL    |                |
| graphid      | int(10) unsigned    | NO   |     | NULL    |                |
| state        | varchar(10)         | YES  |     | NULL    |                |
+--------------+---------------------+------+-----+---------+----------------+
7 rows in set (0.00 sec)
</pre>
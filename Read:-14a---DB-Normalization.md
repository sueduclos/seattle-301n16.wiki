**Database normalization** is a process used to organize a database into tables and columns.  The idea is that a table should be about a specific topic and that and only supporting topics included.

By limiting a table to one purpose you reduce the number of duplicate data contained within your database. This eliminates some issues stemming from database modifications.

There are **three** main reasons to normalize a database.  
* The **first** is to minimize duplicate data 
* The **second** is to minimize or avoid data modification issues
* The **third** is to simplify queries

**Data Duplication**

* ****Duplicated**** information presents **two** problems:

1. It increases storage and decrease performance.
2. It becomes more difficult to maintain data changes.

**Modification Anomalies**

1. Insert anomaly
2. Update anomaly
3. Deletion anomaly

**Search and Sort Issues**

You can eliminate or reduce these anomalies by separating the data into different tables. This puts the data into tables serving a single purpose. The process to redesign the table is database normalization.

There are three common forms of database normalization: 1st, 2nd, and 3rd normal form.

  **First Normal Form** – The information is stored in a relational table with each column containing atomic values. There are no repeating groups of columns.

  **Second Normal Form** – The table is in first normal form and all the columns depend on the table’s primary key.

  **Third Normal Form** – the table is in second normal form and all of its columns are not transitively dependent on the primary key


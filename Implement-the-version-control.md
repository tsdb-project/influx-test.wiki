# Implement the version control

In the Brainflux system, we need to import new data or correct wrong data. While we do the alternation, users should still be able to export data from the database.

In order to achieve this need, we designed a version control system. There are a development influx database and a stable influx database in the system. Every change will be done on the development database and every export will be done on the stable database. After finish the alternation, the manager should publish it. The development database would be merged into the stable database.

## Database structure
we use two tables in the MySQL database to achieve this system. The first one is csv_file and the second one is csv_log. In the csv_file table, apart from the basic information about each CSV file, we add a column called status which is used to save the status of this file in the database. The following table shows the detail.

status No. | explanation
-----------|----------------
0| this file is in the stable database and should not be changed
1| this file is in the stable database and should be deleted
2| this file is in the development database and should be added to the stable database

There is another column in csv_file called the timestamp which is used to record the latest altered time.

The csv_log table is used to save every action about the csv_file table. The following table shows the columns and explanation.

column name|explanation
----------------------|----------------
id|the auto incremental primary key
status| the status of this CSV file when it is recorded in this log
activity| the action of the manager for this file(0 not handled,1 confirmed,2 canceled)
timestamp| the time of this action
filename| name of this file
starttime| record start time
endtime| record end time

## Code running process
Import a new csv file:

```flow
st=>start: import
e=>end
op1=>operation: import it into development database
op2=>operation: add the summary of this file into csv_file and set status as 2
op3=>operation: add log (status=2,activity=0)
st->op1->op2->op3->e
```

delete a csv file:

```flow
st=>start: delete
e=>end
op1=>operation: add the summary of this file into csv_file and set status as 1
op2=>operation: add log (status=1,activity=0)
st->op1->op2->e
```

conform an import:

```flow
st=>start: conform 
e=>end
op1=>operation: select the file from development influx database
op2=>operation: add this file into the stable database
op3=>operation: delete this file from the development influx database
op4=>operation: change the status of this file in the MySQL to 0
op5=>operation: add log (status=2,activity=1)
st->op1->op2->op3->op4->op5->e
```

cancel an import:

```flow
st=>start: cancel
e=>end
op1=>operation: select the file from development influx database
op2=>operation: delete this file from the development influx database
op3=>operation: delete this record from the csv_file table 
op4=>operation: add log (status=2,activity=2)
st->op1->op2->op3->op4->e
```

conform a delete:

```flow
st=>start: delete
e=>end
op1=>operation: delete this record from the csv_file table
op2=>operation: delete this csv file from stable influx database
op3=>operation: add log(status=1,activity=1)
st->op1->op2->op3->e
```

cancel a delete:

```flow
st=>start: cancel
e=>end
op1=>operation: change the status of this file to 0 from the csv_file
op2=>operation: add log(status=1,activity=1)
st->op1->op2->e
```
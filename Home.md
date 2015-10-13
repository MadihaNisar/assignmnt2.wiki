**** CENTRALIZED AND DISTRIBUTED DATABASE****

****Centralized Database****
A Centralized database( sometimes abbreviated CDB ) is a database that is located, stored and maintained in a single location such as a mainframe computer or a server.Users in remote locations access the data the wide area network(WAN) using the application programs provided to access the data.The centralized database(the mainframe or server) should be able to satisfy all the request coming to the system, therefore could easily become a bottleneck. But since all the data reside in a single place it easier to maintain and backup data.Furthermore it is easier to maintain data integrity, because once data is stored.in a centralized database, outdated data is no longer available in other places.
![](img6.jpg)



****Distributed Database****
In a distributed database, the data is stored in a storage devices that are located in different physical locations.They are not attached to a common CPU but the Database is controlled by a central DBMS. Users access the data in a distributed database by accessing the WAN. To keep a distributed database up to date, it uses the replication and duplication processes.the replication process identifies changes in the distributed database and applies those changes to make sure that all distributed database look the same.Depending on the number of distributed database, this process could become very complex and time consuming.The duplication process identifies one database as a master database and duplicate that database.This process is not complicated as the replication process that makes sure that all the distributed  database have the same data.![](rdbms-cluster.jpg)


****Advantages of Centralized Database**** 


1. Data integrity is maximized and data redundancy is minimized, as also implies that a given set of data only  has one primary record.This aid in the maintaining of data as accurate and as consistent as possible and enhances data reliability.
2.General bigger data security as the single data storage location implies only a one possible place from which the database can be attached and sets of data can be stolen with.
3. Better data preservation than other types of database due to often included fault tolerant setup
4. Easier for use by the end user due to the simplicity of having a single database design.
5.Generally easier data portability and database administration.
6.More cost effective than other types of database system.
7.Data kept in the same location is easier to be changed reorganized mirrored or analysed.
8. All the information can be accessed at the same time from the same location.
9. Updates to any given set of data are immediately received by every end user.


****Disadvantages of Centralized Database**** 
1. Centralized database are dependent on the network connectivity the slower the internet connection is, the longer the Database access time needed will be.
2. Limited access by more than one person to the same set of data this can lead to major decreses in the general efficiency of system.
3.If there is no fault tolerant setup and hardware failure occurs all the data within the database will be lost.
4.Since minimal to none data redundancy if a set of data is unexpectedly lost it is very hard to retrieve it back.

****Advantages of Distributed Database****

1. Resiliant ; A problem in one part of the organisation will not stop other branches from working.
2. Security ; Staff accesses can be limited to only their portion of the database.
3. Network traffic is reduced so reducing bandwidth cost.
4. Local database still works even if the company network is temporarily broken.
5. Scaling; If a new store or branch is opened then it is straight forward to add an extra node to distributed database.
6. High performance; Queries and updates are largely local so the there is no network bottleneck.
7. Easier to keep errors local rather than entire organisation being affected.


****Disadvantages Of Distributed Database **** 

1. Complexity; A distributed Database is more complicated to setup and maintain compared to a central database.
2. Security;There are many remote entry points to the system compared to the central database.
3. Data Integrity; More complex to make sure data and indexes are not corrupted.
4. Data needs to be carefully partitioned to make the system as efficient ass possible.
5. Not so efficient if there is heavy interaction between branches in which case a central database is the better option.

   
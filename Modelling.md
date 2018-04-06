The data to be saved in our custom database relates only to Surf locations, and its optimum conditions for this practice, so there is only the need to save data that allow the identification and the conditions for each spot.

For storage we have chosen a non relational database, MongoDB, which offer the following advantages for our project:
* Schema-less storage, as our data schema is likely to change over time this type of storage simplifies is better suited.
* MongoDB has lower latency for each query, as it is doing less work, there are no joins or transactions, which in result means that a higher load in terms of queries can be handled. This is important due to the amount of users the application might have to support.
* Write speed is faster as there are no transactions or rollbacks.
* There are no complex queries or joins, so reading documents is fairly simple.
* It is not affected by SQL injection.
* Horizontally scalable (add more servers, i.e Sharding).
* MongoDB is faster than traditional database systems.

![Model](https://raw.githubusercontent.com/msantos96/PS-Surf/master/iWannaSurfApi/Untitled%20Diagram.xml)







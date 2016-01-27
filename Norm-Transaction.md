# Norm Transaction
[![Maven Central](https://maven-badges.herokuapp.com/maven-central/org.irenical.norm/norm-transaction/badge.svg?style=flat)](http://mvnrepository.com/artifact/org.irenical.norm/norm-transaction)  
Norm module to handle SQL transaction declaration and execution

- Transaction and SQL operations handling
- Plugs to any connection pool
- JDBC driver agnostic
- Ensures resource release

```maven
<dependency>
  <groupId>org.irenical.norm</groupId>
  <artifactId>norm-transaction</artifactId>
  <version>0.3.2</version>
</dependency>
```

A transaction is the sequential execution of several operations. In order for NORM to do it's magic, you must first declare your transaction.  
Let's say you have an urge to query a table full of persons to get a person's ID by it's name. In NORM this would be a transaction that receives a String as input and an Integer as output.  
You need to provide some kind of java.sql.Connection provider, as a lambda to the NormTransaction. This can come from whichever connection source you have on your app. A connection pool is of course highly recommended.  
In this example, the only operation would be a select, responsible for rendering the query, declaring the parameters and reading the ResultSet. You can plug your code to any of these actions, since they are also provided as lambdas.
```java
// declare a new transaction with some connection fetcher
NormTransaction<String, Integer> transaction = new NormTransaction<>(()->myPool.getConnection());

// create a new select operation
NormSelect<String, Integer> select = new NormSelect<>();
// set your query builder
select.setQueryBuilder(context->"SELECT PERSON_ID FROM PEOPLE WHERE NAME=?");
// set your parameter builder, it should match the number of ? above
select.setParametersBuilder(context->Arrays.asList(context.getInput()));
// set your result reader
select.setResultConsumer(context -> {
  ResultSet rs = context.getResultset();
  if(rs.next()){
    return rs.getInt(1);
  }
  return null;
});

// execute the transaction declared in the lines above with this line
// the declared transaction can be reused any number of times
transaction.execute("Obama");
```

## NormContext  
The transaction and the operations are reusable and thread-safe, the actual SQL transaction state is created and passed on through each execution in an object called NormContext. It encapsulates stuff like the PreparedStatement, the ResultSet, the INPUT and OUTPUT object. NormContext is the object each of the lambdas get in order to decide what to do. With this you can do dynamic queries and other useful stuff.


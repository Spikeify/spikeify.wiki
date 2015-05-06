Aerospike allows you to create secondary indexes and query records on them. Spikeify exposes this functionality via native client methods.

### Creating indexes

Indexes are created via native `createIndex(..)` method:

```java
// get native client 
IAerospikeClient client = SpikeifyService.getClient();
// create index
client.createIndex(new Policy(), namespace, setName, indexName, binName, IndexType.STRING);
```

### Dropping indexes

Indexes are dropped via native dropIndex(..)` method:

```java
// get native client 
IAerospikeClient client = SpikeifyService.getClient();
// drop index
client.dropIndex(new Policy(), namespace, setName, indexName);
```

### Querying

After a secondary index is created, you can query on it:

```java
ResultSet<MyEntity> resultSet =  sfy.query(MyEntity.class)
                                    .indexName(indexName)
                                    .setName(setName)
                                    .setFilters(Filter.equal(fieldName, searchedValue))
                                    .now();

// ResultSet implements Iterable
for (MyEntity myEntity : resultSet){
  // do something with myEntity
}

// if you have a large result set and you do not iterate through it entirely,
// then it's advisable to close it so that underlying client performs cleanup
resultSet.close();
```
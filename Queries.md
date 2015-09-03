Aerospike allows you to create secondary indexes and query records on them. Spikeify exposes this functionality via native client methods.

### Creating indexes

Indexes can be created via native `createIndex(..)` method:

```java
// get native client 
IAerospikeClient client = SpikeifyService.getClient();
// create index
client.createIndex(new Policy(), namespace, setName, indexName, binName, IndexType.STRING);
```

Alternatively fields can be annotated with @Indexed to define the desired index to be created

```java
public class EntityIndexed {

	@UserKey
	@Indexed // will be ignored
	public String key;

	@Generation
	public Integer generation;

	// specific index name and type
	@Indexed(name = "index_number", type = IndexType.NUMERIC)
	public int number;

	// default index type
	@Indexed
	public String text;

	@Indexed(collection = IndexCollectionType.LIST)
	public List<String> list;

	@Indexed(collection = IndexCollectionType.MAPKEYS)
	public Map<String, String> mapKeys;

	@Indexed(collection = IndexCollectionType.MAPVALUES)
	public Map<String, String> mapValues;

	@Ignore
	@Indexed // will be ignored
	public String ignored;
```

To trigger index creation just call:
```java
SpikefyService.register(EntityIndexed.class);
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

Alternatively when fields are annotated with @Indexed annotation, index and set name are automatically resolved:

```java
ResultSet<MyEntity> resultSet =  sfy.query(MyEntity.class)
                                    .filter(fieldName, searchedValue)
                                    .now();
```
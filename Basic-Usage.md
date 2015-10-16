Welcome to Spikeify.

Spikeify is a thin wrapper around Aerospike's native client lib, providing a simple record-to-POJO mapping through a simple API.

## Setup

Simply include the `spikeify-xx.jar` lib in your project or add a maven dependency:

```xml
<dependency>
    <groupId>com.spikeify</groupId>
    <artifactId>core</artifactId>
    <version>check for latest version</version>
</dependency>
````

## Records

You can use your POJOs as Records to be saved in Aerospike database. Spikeify offers a set of Java annotations to make mapping easier, but all annotations are optional. 

Here is an example Java class with **optional** annotations:

```java
// optional class-level annotations to define namespace and set names
@Namespace("test")
@SetName("testSet")
public class MyEntity {

	// optional user key, must be Long or String
	@UserKey  
	public Long userId;

	// optional object-level set name
	// overrides class-level setting
	@SetName 
	public String theSetName;

	// optional Generation field
	// only needed if transactions are used
	@Generation 
	public Integer generation;

	// multiple public or private fields
	public int one;
	public String two;
	public double three;
	public float four;
	private short five;
	private byte six;
	public boolean seven;

	// Date field is stored as long timestamp
	public Date eight;

	// List and Map fields are stored as native Aerospike Lists and Maps,
	// which can be indexed and queried
	public List nine;
	public Map ten;

	// Enums are saved as Strings
	public EntityEnum eleven;

	// sets are saved as Lists
	public Set twelve;

	// AsJson annotation transforms object to Json String
	@AsJson
	public EntitySub sub;

	// AnyProperty annotation tells Spikeify to map all unmapped bins to this field
	// field must be of type Map<String, Object>
	@AnyProperty
	public Map<String, Object> unmapped = new HashMap<>();

	// unmappable field must be ignored
	@Ignore
	public java.util.Calendar calendar;

	@Ignore
	public String ignored;

	public short getFive() {
		return five;
	}

	public void setFive(short five) {
		this.five = five;
	}

	public byte getSix() {
		return six;
	}

	public void setSix(byte six) {
		this.six = six;
	}
}
```

Please note:

 - Spikeify saves the internal state of the Java object, i.e. is saves values of all public or private fields. Getters/setters are not used. 
 - When loading data classes are instantiated via a default no-arg constructor.
- All annotations are **optional**

## Basic operations

All database operations are represented as methods on `Spikeify` instance. 

### Getting `Spikeify` instance

To get a `Spikeify` instance use method on `SpikeifyService`. Instances of `Spikeify` are thread-safe. If you use one database server, then the preferred way is to use a global config:

```java
SpikeifyService.globalConfig("defaultNamespace", port, hostnames);
Spikeify sfy = SpikeifyService.sfy();
```

Alternatively you can use `instance("defaultNamespace", port, hostnames)` which always returns a new instance.

### Creating records

The simplest way to create a record by persisting a POJO is to use `create()`  method which returns a command chain:

```java
Key key = sfy.create("exampleUserKey", object).now();
````

The `.now()` executes command synchronously, blocking until result is returned. In this case the namespace used was a default namespace provided in global config. The set name used was the simple name of the object's class.

To explicitly set namespace and set name, use methods provided on Key:

````java
Key key = new Key (namespace, setname, userKey);
sfy.create(key, object).now();
```

or alternatively use methods on command chain:

````java
Key key = sfy.create(userKey, object).namespace(namespace).setName(setname).now();
```

If your POJO has `@UserKey` annotation present on a fields, as shown in example above, then you can simply do:

````java
Key key = sfy.create(objectWithAnnotations).now();
```

#### Autogenerating user keys
If desired the `@UserKey` annotation can provide an auto-generated `String` or `Long` key.

````java
public class MyEntity {

	// optional user key, must be Long or String
	@UserKey(generated = true)  
	public Long userId; 
        ...
``` 

By default a 10 char/digit key will be generated when:
````java
sfy.create(autoEntity).now();
``` 

If a special key generator should be used one can implement `UserKeyGenerator` and provide it in `@UserKey` annotation.

````java
public class MyEntity {

	// optional user key, must be Long or String
	@UserKey(generated = true, generator = MyKeyGenerator.class, length = 20)  
	public Long userId; 
        ...

public class DummyKeyGenerator implements UserKeyGenerator {

	@Override
	public String generateString(int length) {
                // length is 20 as given in annotation
		return generatedKey;
	}

	@Override
	public long generateLong(int length) {

		return generetedLongKey;
	}
}
``` 

NOTE: `create()` will throw an exception if record with given key already exists.

The `create` method has multi-create variant `createAll(..)` which creates multiple records with one call.

### Updating records

Updating records is almost identical to creating records, the difference being that if the record does exist it will be updated instead of created.

````java
Key key = sfy.update(objectWithAnnotations).now();
```

The update process normally only updates bins that were changed. This is achieved by consulting an internal thread-local cache. This cache is however only effective if the record being updated was beforehand loaded through Spikeify in the same thread. e.g. a load-change-update pattern is employed.
If before update, the record was not loaded, then the cache will not be effective. The result will be that all bins within a record will be updated, whether their values changed or not. This results in a slightly less-optimal update call to the database.

The `update` method has multi-update variants `updateAll(..)` which update multiple records with one call.

### Loading records

Loading record is performed via the `get(..)` method:

```java
MyEntity myEntity = sfy.get(MyEntity.class).key(recordKey).now();
```

The `get` method has multi-get variants `getAll(..)` which get multiple records with one call.

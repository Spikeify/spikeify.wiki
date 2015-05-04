Welcome to Spikeify.

Spikeify is a thin wrapper around Aerospike's native client lib, providing a simple record-to-POJO mapping through a simple API.

## Setup

Simply include the `spikeify-xx.jar` lib in your project or add a maven dependency.

## Records

You can use your POJOs as Records to be saved in Aerospike database. Spikeify offers a a set of Java annotations to make mapping easier, but they are all optional. 

Here is an example Java class with optional annotations:

```
public class RecordOne {

        // optional user key, must be Long or String
	@UserKey  
	public Long userId;

        // optional SetName - this is set dynamically, per-object
	@SetName 
	public String theSetName;

        // optional Generation field
        // needed if transactions are used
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
        // Date field is stored as timestamp
	public Date eight;

        // List and Map fields are stored as native Aerospike Lists and Maps,
        // which can be indexed and queried
	public List nine;
	public Map ten;

        // Enums are saved as Strings
	public EntityEnum eleven;
        // sets are saved as Lists
	public Set twelve;

        // AsJson annotation invokes Json serialization to String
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

```
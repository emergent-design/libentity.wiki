A parser is used to emit or parse an object in serialised form. Although the parsers themselves work directly with trees, there are helper functions in the base ```entity``` class which will convert that entity to/from a tree and invoke the required parser.

The following examples will make use of this structure:

```cpp
struct Simple : entity
{
	string name;
	bool flag;
	int integer;

	void create_map()
	{
		map("name", this->name);
		map("flag", this->flag);
		map("integer", this->integer);
	}
};
```

which has been initialised as follows

```cpp
Simple simple;
simple.name	= "simple";
simple.flag	= true;
simple.integer	= 42;
```

---

JSON
----

Prerequisite: ```#include<entity/json.h>```

### Serialisation

```cpp
cout << simple.to<json>() << endl;
```

will produce

```
{"flag":true,"integer":42,"name":"simple"}
```

### Deserialisation

```cpp
simple.from<json>(serialisedString);
```

---

BSON
----

Prerequisite: ```#include<entity/bson.h>```

### Serialisation

```cpp
simple.to<bson>();
```

will produce a binary string containing

```
0x26 0x00 0x00 0x00 0x08 0x66 0x6c 0x61 0x67 0x00 0x01 0x10 0x69 0x6e 0x74 0x00
0x2a 0x00 0x00 0x00 0x02 0x6e 0x61 0x6d 0x65 0x00 0x07 0x00 0x00 0x00 0x73 0x69
0x6d 0x70 0x6c 0x65 0x00 0x00
```

### Deserialisation

```cpp
simple.from<bson>(serialisedString);
```

---

XML
---

Prerequisite: ```#include<entity/xml.h>```

### Serialisation

```cpp
cout << simple.to<xml>() << endl;
```

will produce

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?><entity><flag value="true" /><integer value="42" /><name>simple</name></entity>
```

### Deserialisation

```cpp
simple.from<xml>(serialisedString);
```

---

Pretty printing
---------------

Each of the parsers (where appropriate) will accept a pretty print flag in the ```to<>``` function. For example:

```cpp
cout << simple.to<json>(true) << endl;
```

will produce

```
{
  "flag": true,
  "integer": 42,
  "name": "simple"
}
```

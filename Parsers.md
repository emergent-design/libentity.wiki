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

JSON
----

Prerequisite: ```#include<entity/json.h>```

### Serialisation

```cpp
Simple simple;
simple.name	= "simple";
simple.flag	= true;
simple.integer	= 42;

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

XML
---

Prerequisite: ```#include<entity/xml.h>```

### Serialisation

```cpp
Simple simple;
simple.name	= "simple";
simple.flag	= true;
simple.integer	= 42;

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

Pretty printing
---------------

Each of the parsers will accept a pretty print flag in the ```to<>``` function. For example:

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


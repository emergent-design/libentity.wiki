Entity is an abstract base class from which you derive any classes or structures that you wish to serialise/deserialise. 


Create map
----------

Any class/struct that is derived from entity must implement the ```create_map``` function, for example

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

The ```map``` helper function takes a string name which will be used when emitting/parsing that value, this does not have to be the same name as the member variable itself which is useful for handling differences in objects that originated elsewhere.

There is also a macro named ```automap``` that will use the name of the parameter as the mapping key. In this case avoid the use of ```this->```.

```cpp
struct Simple : entity
{
	string name;
	bool flag;
	int integer;

	void create_map()
	{
		automap(name);
		automap(flag);
		automap(integer);
	}
};
```


Collections
-----------

Entities can contain collections but they have to be in the form ```std::vector<T>``` or ```std::map<string,T>``` where ```T``` is a supported type. 

```cpp
struct Collection : entity
{
	std::vector<string> strings;
	std::vector<double> doubles;
	std::vector<byte> binary;
	std::map<string, string> dictionary;

	void create_map()
	{
		map("strings", this->strings);
		map("doubles", this->doubles);
		map("binary", this->binary);
		map("dictionary", this->dictionary);
	}
};
```

The above example should be fairly self-explanatory except there is a special case: ```std::vector<byte>``` will be serialised to or deserialised from a string using base64. Note: ```byte``` is a typedef for ```unsigned char``` that is included in the libentity headers.


Complex objects
---------------

Complex object trees will be mapped automatically as long as each class or structure in that tree is derived from entity.

```cpp
struct Complex : entity
{
	std::vector<Simple> entities;
	Collection collection;
	Simple simple;

	void create_map()
	{
		map("entities", this->entities);
		map("collection", this->collection);
		map("simple", this->simple);
	}
};
```
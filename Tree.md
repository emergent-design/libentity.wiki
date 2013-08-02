Tree provides a simple object tree representation where the values are stored in a property map with string names. The supported value types match those found in JSON: string, number, boolean, array, object and null.

This tree structure is easy to traverse and populate which simplifies the task of implementing emitters and parsers. [[Entity]] works by mapping to/from a tree which in turn can be serialised/deserialised by a parser.

Although implementing your objects by deriving them from entity is the recommended method, you can work with trees directly as documented here.


Populating a tree
-----------------

A tree is populated using the ```set``` function.

```cpp
auto t = tree()
    .set("string", "string value")
    .set("integer", 42)
    .set("floating", 3.14)
    .set("boolean", true)
    .set("array", vector<int> { 1, 2, 3 })
    .set("tree", tree().set("name", "child"));
```

There are overloads that support all of the basic types described [in the readme](https://github.com/emergent-design/libentity#mapped-types), with the exception that a child object is simply represented by another tree.


Reading from a tree
-------------------

Assuming that you know what properties are available in a given tree, they can be accessed with calls to the ```get``` function. If you do not know what properties are available then the property map is a publicly visible member inside the tree (check the source to see how it works).

### Reading a simple value

```cpp
value = t.get<string>("name");			// Implicit default
value = t.get("name", string("default value"));	// Explicit default

value = t.get<int>("name");	// Implicit default
value = t.get("name", 42);	// Explicit default

value = t.get<double>("name");	// Implicit default
value = t.get("name", 42.0);	// Explicit default

value = t.get<bool>("name");	// Implicit default
value = t.get("name", true);	// Explicit default
```

If a property of that name does not exist or is of the incorrect type then the default value will be returned.

### Reading an object

A child object is simply another tree.

```cpp
child = t.get("name");
```

If a property of that name does not exist or is not an object then an empty tree will be returned.

### Reading an array

```cpp
std::vector<int> values		= t.array<int>("name");
std::vector<tree> children	= t.array<tree>("name");
```

If a property of that name does not exist or is not an array then an empty vector will be returned. The vector will only be populated with values that match the requested type.

### Reading a dictionary

```cpp
std::map<string, int> dictionary = t.map<int>("name");
```

If a property of that name does not exist or is not an object then an empty map will be returned. The map will only be populated with values that match the requested type.


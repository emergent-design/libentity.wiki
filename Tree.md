Tree provides a simple object tree representation where the values are stored in a property map with string names. The supported value types match those found in JSON: string, number, boolean, array, object, null, and also include a special case for binary data (`vector<byte>`).

This tree structure is easy to traverse and can be [serialised/deserialised](../Codecs#trees) in a similar way to entities. It can be particular useful if you need to encode or decode some data but do not want to create an entity type specifically for the task.

Populating a tree
-----------------

A tree can be populated using the fluent ```set``` function,

```cpp
auto t = tree()
    .set("string", "string value")
    .set("integer", 42)
    .set("floating", 3.14)
    .set("boolean", true)
    .set("array", vector<tree> { 1, 2, 3 })
    .set("tree", tree().set("name", "child"));
```

or via an initialiser list.

```cpp
tree t = {
    { "string", "string value" },
    { "integer", 42 },
    { "floating", 3.14 },
    { "boolean", true },
    { "array", vector<tree> { 1, 2, 3 }},
    { "tree", {
        { "name", "child" }
    }}
};
```


Reading from a tree
-------------------

Leaf nodes of the tree are actually tree structures themselves. The tree structure contains helper functions to retrieve the leaf value as an expected type. Using the example tree from above, the following simple values can be read:

```cpp
string value = t["string"].as_string();
long value   = t["integer"].as_long();
double value = t["floating"].as_double();
bool value   = t["boolean"].as_bool();
```

Each of these will attempt to convert the value where appropriate and if not possible will return the default value for the requested type. Each of the `as_` functions also accepts a default value which will be used if necessary.

### Reading an array

```cpp
vector<tree> value = t["array"].as_array();
```

This will return an empty vector if the node type was not array.


### Reading an object

A child object is simply another tree.

```cpp
tree child  = t["tree"];
string name = t["tree"]["name"].as_string();
```

If a property of that name does not exist or is not an object then an empty tree will be returned.


### Iterating over a tree

The children of a tree are publicly available in a `std::map<string, tree>` and can be iterated over or recursively walked.

```cpp
if (t.get_type() == tree::Type::Object)
{
    for (auto &i : t.children)
    {
        cout << i.first << ": " << i.second.as_string() << endl;
    }
}
```

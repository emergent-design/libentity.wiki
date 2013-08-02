Entity is an abstract base class from which you derive any classes or structures that you wish to serialise/deserialise. 


Map
----

Any class/struct that is derived from entity must implement the ```map``` function, for example

```cpp
struct Simple : entity
{
    string name;
    bool flag;
    int integer;

    mapping map()
    {
        return mapping() << ref(name) << ref(flag) << ref(integer);
    }
};
```

The ```ref``` helper macro expands to create a ```mapping::reference``` where the name is 
that of the parameter being referenced. If you need to deserialise objects that originated
elsewhere then you can specify a custom name where required: ```ref("int", integer)```.

Since the automatic naming is based on a macro avoid the use of ```this->``` otherwise it
will become part of the name.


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

    mapping map()
    {
        return mapping() << ref(strings) << ref(doubles) << ref(binary) << ref(dictionary);
    }
};
```

The above example should be fairly self-explanatory except there is a special case: ```std::vector<byte>``` will be serialised to or deserialised from base64 in situations where the parser format does not support binary (e.g., JSON). Note: ```byte``` is a typedef for ```unsigned char``` that is included in the libentity headers.


Complex objects
---------------

Complex object trees will be mapped automatically as long as each class or structure in that tree is derived from entity.

```cpp
struct Complex : entity
{
    std::vector<Simple> entities;
    Collection collection;
    Simple simple;

    mapping map()
    {
        return mapping() << ref(entities) << ref(collection) << ref(simple);
    }
};
```


Inheritance
-----------

An entity can derive from another entity as long as the ```map``` function is overridden
properly.

```cpp
struct Base : entity
{
    string name;

    mapping map()
    {
        return mapping() << ref(name);
    }
};

struct Derived : Base
{
    bool flag;
    int integer;

    mapping map()
    {
        return Base::map() << ref(flag) << ref(integer);
    }
};
```
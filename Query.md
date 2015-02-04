The query header provides LINQ-to-object style functionality for standard container types.

Introduction
------------

You begin by including the query header,
```cpp
#include <entity/query.hpp>
using namespace ent;
```
Then you start working with a standard container type such as a vector of strings,
```cpp
vector<string> strings = { "lorem", "ipsum", "dolor", "sit", "amet" };
```
To create a query object simply invoke the helper function,
```cpp
from(strings)
```
You could then query them in a specific order,
```cpp
from(strings)
    .order_by<string>([](auto &s) { return s; })
```
And then aggregate them into a single string,
```cpp
from(strings)
    .order_by<string>([](auto &s) { return s; })
    .aggregate([](auto &acc, auto &s) { return acc + " " + s; });
```
Which would produce the following,
```
amet dolor ipsum lorem sit
```

Complete Example
----------------

```cpp
#include <iostream>
#include <entity/query.hpp>

using namespace std;
using namespace ent;


struct Simple
{
    string name = "default";
    bool flag   = false;
    int integer = 0;

    Simple() {}
    Simple(string name, bool flag, int integer) : name(name), flag(flag), integer(integer) {}
};


int main(int argc, char *argv[])
{
    vector<Simple> objects = {
        { "a", false, 42 },
        { "b", true, 7 },
        { "c", true, 64 },
        { "d", false, 1 }
    };

    for (auto &o : from(objects).where([](auto &o) { return o.integer > 10; }))
    {
        cout << o.name << ", " << o.integer << endl;
    }

    return 0;
}
```
which will produce
```
a, 42
c, 64
```

As you can see, the query object provides iterators making it suitable for range-based for loops. It also uses a deferred execution model, meaning that the results of the query are not determined until necessary. This would usually be during iteration, conversion to a container type or by invoking a query method that generates a final result (such as the call to `aggregate(...)` in the introduction example).


Reference
---------

The following is the list of functions supported by the query interface. The template type `T` is that of the current instance of query object. The `vector<Simple>` and the `vector<string>` defined above are used in any examples.

### Aggregate

```cpp
T aggregate(std::function<const T(const T&, const T&)> accumulator)
template <class U> U aggregate(const U seed, std::function<const U(const U&, const T&)> accumulator)
template <class U, class V> V aggregate(const U seed, std::function<const U(const U&, const T&)> accumulator, std::function<const V(const U&)> selector)
```

### All
### Any
### Average
### Concat
### Contains
### Count
### Default If Empty
### Distinct
### Element At
### Element At Or Default
### Except
### First
### First Or Default
### Last
### Last Or Default
### Max
### Min
### Order By
### Reverse
### Select
### Sequence Equal
### Single
### Single Or Default
### Skip
### Skip While
### Sum
### Take
### Take While
### Then By
### To Container
### Where
### Zip

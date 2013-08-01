A parser in libentity is simply a class that contains two public functions:

```cpp
static std::string to(const tree &item, bool pretty, int depth = 0);
static tree from(const std::string &text);
```

Since they are static there is no parser base class to derive from, but if these functions are not present then you will get a compiler error when you attempt to use it.

The ```to``` function must stringify an object tree. The ```pretty``` flag will enable pretty printing where appropriate and the ```depth``` parameter is used to keep track of indentation depth when pretty printing.

The ```from``` function must parse a string into an object tree.

Take a look at the existing parsers to see how they work with the ```tree``` structure.

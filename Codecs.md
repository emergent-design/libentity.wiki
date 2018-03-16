A codec is a class that is responsible for serialising/deserialising an entity in a particular format. It is used as a template argument to an appropriate encode/decode function.

Example prerequisite: `#include <entity/json.hpp>`


## Entities

An example of entity serialisation/deserialisation using the `json` codec and the [`Simple` entity](Entity#describing-the-entity).

```cpp
auto simple = ent::decode<json, Simple>(JSON_STRING);

cout << ent::encode<json>(simple) << endl;
```

## Trees

An example of tree serialisation/deserialisation using the `json` codec.

```cpp
auto t = ent::decode<json>(JSON_STRING);

cout << ent::encode<json>(t) << endl;
```

# Available codecs


## JSON

Requires: `#include <entity/json.hpp>`

Provides: `json` and `prettyjson`

Where `prettyjson` produces pretty-printed JSON. The JSON codec will encode a binary blob (`vector<byte>`) as base-64.


## BSON

Requires: `#include <entity/bson.hpp>`

Provides: `bson`

The BSON codec will encode a binary blob as binary and is therefore the more efficient choice for entities that regularly include binary data.

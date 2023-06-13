# what is pios?

pios is a file format for storing regiestry keys and values.

# how to use pios

pios is very easy to use. here is an example of a pios file:

```
[Section1]
option1 = Value1
option2 = Value2

[Section2]
option3 = Value3
option4 = Value4
```

# how to use pios in python

just import configparser and use it like this:

```python
import configparser
config = configparser.ConfigParser()
config.read('example.pios')
print(config['Section1']['option1'])
```

# how to use pios in shell

just use the pios command like this:

```
pios example.pios
```

the pios command only makes an example file for now.

# how to use pios in c++

just use the pios class like this:

```cpp
#include <iostream>
#include "pios.h"

> Kuniri has its own output pattern applied to xml. Here, we explain the basic format, and introduce all kinds of information which kuniri can extract the from source code.

# Files included in the program

> A common resource for many programming languages are the ability to include other files in your program. kuniri is able to extract this kind of information, and put it in a data structure called "externRequirementData". See below a basic example:

See this ruby code:

```ruby
...
require_relative 'attribute_state'
require 'libxml'
...
```

It will be translated to:

```xml
<externRequirementData name="attribute_state"/>
<externRequirementData name="libxml"/>
```

> Remember, kuniri was designed to be a generic parser. It means, the xml output will be the same for any kind of language which kuniri can handle. For example:

```c
...
#include <attribute_state.h>
#include <libxml.h>
...

translated to:

```xml
<externRequirementData name="attribute_state"/>
<externRequirementData name="libxml"/>
```

> As you can see, the output will be the same.

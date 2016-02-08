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
```

translated to:

```xml
<externRequirementData name="attribute_state"/>
<externRequirementData name="libxml"/>
```

> As you can see, the output will be the same.

Summary:

| Node name     | Parameters    | Description  |
| ------------- |:-------------:|:------------:|
| externRequirementData    | name          | Included file name |

# Modules

> Kuniri, can extract modules. See the example below:

```ruby
...
module 'Languages'
...
```
Translated to:

```xml
<moduleData name="Languages"/>
```

Summary:

| Node name     | Parameters    | Description  |
| ------------- |:-------------:| ------------:|
| moduleData    | name          | Module's name |

# Comments

> kuniri is able to extract comments, associated with classes, methods, constructors, attributes, and global functions. See the example below:

```ruby
...
# This class is able to...
class Xpto
end
...
```
Translated to:

```xml
<classData name="Xpto" visibility="public">
    <commentData text="This class is able to..."/>
</classData>
```

> Python example:

```python
...
# This class is able to...
class Xpto
    """
    This class is able to...
    """
...
```

translated to:

```xml
<classData name="Xpto" visibility="public">
    <commentData text="This class is able to..."/>
</classData>
```

> Obs: At this moment, we only have ruby parser. However, as you can see in the xml output above the final result must be the same for anylanguage.

Summary:

| Node name     | Parameters    | Description  |
| ------------- |:-------------:| ------------:|
| commentData    | text          | Text comment |

# Classes

> Classes it is another common feature provided for many languages. Consequently, kuniri is able to extract this kind of information too. See the example below:

```ruby
...
class Xpto
end
...
```

translated to:

```xml
<classData name="Xpto" visibility="public">
</classData>
```

> Inside classData we can have another kind of tags. Basically, it can has:
* Inheritance
* Attributes
* Constructors
* Methods

Summary:

| Node name     | Parameters    | Description  |
| ------------- |:-------------:| ------------:|
| classData    | name          | Class name |

# Attributes

> Attributes are always found inside classes, and it keeps the information about class attributes. See:

```ruby
...
class Xpto
  attr_read :path
end
...
```

translated to:

```xml
...
<classData name="Xpto" visibility="public">
  <attributeData name="path" visibility="public"/>
</classData>
...
```

Summary:

| Node name     | Parameters    | Description  |
| ------------- |:-------------:|:------------:|
| attributeData | name          | Attribute name |
|               | visibility    | Attribute visibility |

# Constructors

> A constructor can be found inside classes, the general behaviour is really similar to method and functions. The only difference is the way as the name is assigned. See:

```ruby
...
class Xpto
  def initialize
  end
end
...
```

Translated to:

```xml
...
<classData name="Xpto" visibility="public">
  <constructorData name="initialize" visibility="public">
  </constructorData>
</classData>
...
```

Summary:

| Node name     | Parameters    | Description  |
| ------------- |:-------------:|:------------:|
| constructorData | name          | Constructor name |
|               | visibility    | Constructor visibility |

# Methods

# Functions

# Conditionals

# Repetitions
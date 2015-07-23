> The main goal of this section is provide the required knowledge for understand
next section and help you to take advantage of this documentation. Maybe you
already know all the subject here, in this case, do NOT jump this section,
just take a fast look.

# UML and the relationship with code

> Since I started my studies in software engineering, I noticed that many people
know class diagram, but just a few people really know ho to translate it to
code. I suffered with this same problem for long time, since the day that I
have read the book PHP: Programming with Oriented Object written by Pablo
Dall'Oglio. In the chapter two of this book, the author made a review about
PHP and UML, and explained the meaning of each UML representation in code.

> I will not focus on every details, about the translation of UML to code, I
will just focus on the most "misunderstood" notations.

## Association

![alt text](https://github.com/rodrigosiqueira/kuniri/wiki/images/assotiation.png "Association")

> The figure above shows the association between two class, in the case,
provider attribute in product keeps a reference to memory where we can find
another object which we can use their methods and attributes. When we think
in code, the common way to implement association is having one object as
attribute of the others. See the code below with the implementation of the
association of the last picture:

```
class Provider
  attr_accessor :id
  attr_accessor :name
  attr_accessor :type
  attr_accessor :address
end

class Product
  attr_accessor :id
  attr_accessor :name
  attr_accessor :provider
end
``` 

## Aggregation

> In Aggregation one object make an extern object as part of it self, so the
parent objects can use the functionalities of the aggregation objects. In
the aggregation, the object can aggregate a lot of objects using an Array.

![alt text](https://github.com/rodrigosiqueira/kuniri/wiki/images/aggregation.png "Aggregation")

> Basket can have any kind of products, because of this we need to create one
method to "aggregate" the products to the basket. The other method in basket
using the products added. See the code bellow with the implementation.

```
class Basket
  @items

  def add_item(pProduct)
    @items.append(pProduct)
  end
end
```

> Notice that "basket" never create an object of Product, it just use it.
Finally, if basket is destroyed, all the products still in the memory.

## Composition

> In composition, the parent object really have the object in the memory, in
other words, parent object creates the child object inside it. If the parent
object is destroyed. 

![alt text](https://github.com/rodrigosiqueira/kuniri/wiki/images/composition.png "Composition")

> See the code below with the implementation:


```
class Contact
  @name
  @telephone
  @email

  def set_contact(name, telephone, email)
    @name = name
    @telephone = telephone
    @email = email
  end

end

class Provider
  @code
  @socialReason
  @address
  @city
  @contact

  def initialize
    @contact = Contact.new
  end

  def set_contact(name, telephone, email)
    @contact.set_contact(name, telephone, email)
  end
end
```

> Notice in the code above, that Provider is responsible for create an instance
of Contact.

# Design Patterns

> Kuniri make use of a set of design pattern, before we introduce our
architecture, we believe that is a good idea to introduce the used patterns.
Basically, we will show here three main patterns used in the project: State,
Template Method, and Strategy. All the explanations used here, are based on
the book "Design Pattern, Element of Reusable Object-Oriented Software - GoF".

## State

> This pattern allow an object to change its behaviour when its internal state
changes. The object will appear to change its class. This pattern encapsulate
the states in a separated classes, and delegates the tasks to the objects that
represents the current state, we know that the behaviour changes with the
internal state. Finally, if an object that you use can totally change their
behaviour, then you will feel like the new instances was created based on
other class. Actually, you know that we use the composition for create the
idea of change class by the reference of many different objects.

![alt text](https://github.com/rodrigosiqueira/kuniri/wiki/images/state.png "State")

> The class diagram above, illustrates the structure of pattern state. The
class Context, defines the interface of interest to clients, and maintains
an instance of a ConcreteState subclass that defines the current state.

> The State class, defines an interface for encapsulating the behaviour
associated with a particular state of the Context. Finally, ConcreteState
subclasses implements a behaviour associated with a state of the Context.



## Template Method

> Define the skeleton of an algorithm in an operation, deferring some steps to
subclasses. Template Method lets subclasses redefine certain steps of an
algorithm without changing the algorithm's structure. Basically, this pattern
are based on the creation of template for one algorithm. Those templates are
a simple templates, or more deeply, it is one method which define one
algorithm like a sequence of steps. One or more of those steps can be defined
as abstract and implemented by a subclass. This ensures that the algorithm
structure still unchanged, even the subclasses provide parts of the
implementation.

![alt text](https://github.com/rodrigosiqueira/kuniri/wiki/images/template.png "Template")

The figure above illustrates the overview of template pattern. The
AbstractClass, defines primitive operations that concrete subclasses define to
implement steps of an algorithm. Implements a template method defining the
skeleton of an algorithm. The template method calls primitive operations as
well as operations defined in AbstracClass or those of other objects. Finally,
ConcreteClass implements the primitive operations to carry out
subclass-specific steps of the algorithm.


> This section focuses on Kuniri's architecture, our main objective, it is making you comfortable enough to understand the way which our classes are related. We are NOT interested on code details in this section, instead of it, we want to make you comfortable with the project and reduce the learning curve to understand the code. We divided this section based on Kuniri's modules, and at the end, we have a fast discussion about our architecture philosophy. :smile:

# Container data

> As the point of view of architecture, our main goal it was to create a generic interface which can be easily added new languages under Kuniri, and converge it to a standardized output. In this sense, we divided kuniri's architecture into three main parts: data container, abstract container, and state machine. The picture below, shows the set of classes responsible for building our data information:

![alt text](https://github.com/kuniri/kuniri/wiki/images/container_data.png "Container Data")

> The basic idea behind our data structure, it was based on finding all common elements between different languages. The set of classes above, gives an overview of how we have built it. For example, think about "classes", what kind of element it is possible to find inside it? Essentially, you can find: attributes, constructors, and methods (obviously we can find another kind of elements, however, we are interested on common elements not the exceptions). "Data container" represents this model, look carefully at the image above and then go to "language/container_data" to inspect the code.

> To make clear, let's take a look at class "ClassData".

![alt text](https://github.com/kuniri/kuniri/wiki/images/classData.png "Class data")

> This class inherit from "BasicData", which have two basic attributes: name and visibility. Additionally, it  has information about methods, constructors and attributes. We tried to keep all code related to data, as simple as possible. See the piece of code below:

```ruby
 ...
 class ClassData < Languages::BasicData

    public

      attr_accessor :inheritances
      attr_reader :attributes
      attr_reader :methods
      attr_reader :constructors

      def initialize
        @inheritances = [] 
        @attributes = []
        @methods = []
        @constructors = []
        @visibility = "public"
      end

      def add_attribute(pAttribute)
        # Rememeber, attribute can be a list of AttributeData
        pAttribute.each do |attributeElement|
          return unless attributeElement.is_a?(Languages::AttributeData)
          @attributes.push(attributeElement)
        end
      end

      def add_method(pMethod)
        return unless pMethod.is_a?(Languages::FunctionData)

        @methods.push(pMethod)
      end

      def add_constructor(pConstructor)
        return unless pConstructor.is_a?(Languages::FunctionData)

        @constructors.push(pConstructor)
      end
  end
```

> Generally speaking, we can see all classes related to the data container as a form to be filled by other methods. Actually, all method's signature in the abstract container (it will be explained in the next section) returns one of the data types specified in data container .

# Abstract  container

> Abstract Container is a set of abstract classes, whose the main objective it is providing a common interface of methods to be overridden by any specific implementation. This interface is responsible for making our parser generic. Firstly, because any kind of language has its specific implementation of those methods. Secondly, because our state machine uses those methods to change their state without knowing anything about specific language (next section we talk about the state machine).

![alt text](https://github.com/kuniri/kuniri/wiki/images/abstract_container_ruby.png "Abstract container with ruby")

> As you can notice in the picture above, we have one abstract class for each kind of element related to oriented object or procedural language (attention, this image is a simplification of the real  implementation). Each new language added to kuniri, have to implement their concrete classes based on those abstract classes. This is an important architectural decision, because we kept the method's signature for all kinds of languages and delegate the implementation. If you look to in the picture above, you can see specific classes for ruby, for example, the class "ClassRuby" has the specific implementation for extract ruby classes from source code. In the case of new parser, the process will be the same, for example, if we want to add Java parser, you will create a class called "ClassJava" inheriting from "Class".

> Let's carefully look at the classes below, and understand how it works:

![alt text](https://github.com/kuniri/kuniri/wiki/images/function_behaviour.png "Function Behaviour")

> As you can see, the parent class only provides a set of methods to be overridden by child classes. The class that inherit it, just focuses on "how to extract" the information and filled it in the correct data structure. In the picture above, we have a "Construct" class and the concrete class "ConstructorRuby". If you take a look at "get_constructor" in a "ConstructorRuby", you will see a bunch of regex and code focused on information extraction. At the end of the execution of this method, it will return "nil" in the case of not find any constructor or an object of "FunctionData" (remember the container data, of the last section).

> Finally, just for final study, let's take a very brief look at the code.
See:

```ruby
 class Attribute

    public

      def get_attribute(pLine)
        raise NotImplementedError
      end

    protected

      def detect_attribute(pLine)
        raise NotImplementedError
      end

      def remove_unnecessary_information(pString)
        raise NotImplementedError
      end

      def prepare_final_string(line)
        raise NotImplementedError
      end

      def handle_multiple_declaration_with_comma(pString)
        raise NotImplementedError
      end

      def handle_multiple_declaration_with_equal(pString)
        raise NotImplementedError
      end

      def handle_line_declaration(pString)
        raise NotImplementedError
      end

  # Class
  end
  
  ...
  
   class AttributeRuby < Languages::Ruby::VariableBehaviourRuby

      public

        def initialize
          @log = @settings = Kuniri::Setting.create.log
          @attributeList = []
        end

        def get_attribute(pLine)
          result = detect_attribute(pLine)
          return nil unless result

          @log.write_log("Info: Prepare to get attribute.")

          listOfAttributes = []

          # Has comma? Split string by comma
          result = remove_unnecessary_information(result)

          # Separated by comma, equal or the common case
          if result.scan(/,/).count >= 1
            listOfAttributes = handle_multiple_declaration_with_comma(result)
          elsif result.scan(/=/).count > 1
            listOfAttributes = handle_multiple_declaration_with_equal(result)
          else
            listOfAttributes = handle_line_declaration(result)
          end

          return listOfAttributes
        end

    protected

      # Override
      def detect_attribute(pLine)
        regexExp = /^\s*(?:@|attr_(?:accessor|read|write))(.*)$/
        return nil unless pLine =~ regexExp
        return pLine.scan(regexExp)[0].join("")
      end

      # Override
      def remove_unnecessary_information(pString)
        return pString.gsub!(/\(.*\)/,"") if pString =~ /\(.*\)/
        return pString
      end

      # Override
      def prepare_final_string(pString)
        if pString =~ /\s+|:|@|=/
          return pString.gsub!(/\s+|:|@|=/,"")
        end
        return pString
      end

      # Override
      def handle_multiple_declaration_with_comma(pString)
        listOfAttributes = []
        pString = pString.split(",")
        pString.each do |variable|
          return nil if variable.scan(/=/).count > 1

          variable = variable.scan(/.*=/).join("") if variable =~ /.*=/

          return nil if variable =~ /\./

          variable = prepare_final_string(variable)
          attribute = Languages::AttributeData.new(variable)
          listOfAttributes.push(attribute)
        end

        return listOfAttributes
      end

      # Override
      def handle_multiple_declaration_with_equal(pString)
        ... code ...
      end

      # Override
      def handle_line_declaration(pString)
        ... code ...
      end

    #Class
    end
```

> The snippet of code above, illustrates how the implementation of any specific parse will looks like. At the top, you can see the abstract class with method signatures and in the middle of the code you can see the specific implementation made of ruby.

# State Machine

> Kuniri's State Machine (SM), it is the "motor/heart" of the project. If you think about the last sections, you will see that all those parts are really important, however, they are not sufficient to make the parser works. The state machine is responsible for analysing each line, and verify which state is the next. Kuniri is flexible enough to have more than one state machine, it means you can have any kind of languages supported by our project (you just have to work on a new state machine). Currently, we have a state machine for handling oriented object and procedural paradigm.

> When we designed our SM, we tried to keep focuses on making it simple and flexible. Before we talk about our strategy, take a look at the modeled state machine of the project:

![alt text](https://github.com/kuniri/kuniri/wiki/images/state_machine.png "State Machine")

> Slow down, and relax... the image above can scare at the first glance, but it is very simple to understand. Basically, the above image describes how our parser works based on the inputs. For example, if the current line indicates that is a class, then the parser enter in this state and it can go only to states related to class (attributes, methods, etc.). Let's look more closely a small set of states, see the picture below:

![alt text](https://github.com/kuniri/kuniri/wiki/images/state_machine_step.png "State Machine - Steps")

> Our state machine always starts at the "idle" state, and based on the input, it can go in many directions. Supposing the current line which kuniri analyses it is a class, for example, the current line it is "class Xpto". Once the state machine detects the class, it changes from "idle" to "class" state, it means we are expecting only elements related to class until we don't reach the end of the "class". 

> We recommend you to invest some minutes to try to understand the state machine described here. If you don't feel comfortable with this notation, we recommend you to take a read about state machine in Wikipedia. Let's take a look at the implementation of this state machine, see the picture below:

![alt text](https://github.com/kuniri/kuniri/wiki/images/stateMachineAbstraction.png "Patter State applied to Kuniri")

> To make the state machine described in the beginning of this section, we decided to use the state pattern. We have, one abstract class that keeps all the necessary methods to be used by child class, and we have one specific class for each state.

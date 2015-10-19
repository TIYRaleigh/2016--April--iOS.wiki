### (Not exhaustive)

#### Class

A class is a template for an object. It contains the code which defines how an object (see __Object__ below) will behave and interact either with each other, or with it.

#### Encapsulation

> Encapsulation is the packing of data and functions into a single component. The features of encapsulation are supported using classes in most object-oriented programming languages, although other alternatives also exist. It allows selective hiding of properties and methods in an object by building an impenetrable wall to protect the code from accidental corruption.

-- Wikipedia definition of encapsulation.

#### Subclassing

Subclassing is the process by which one class inherits functionality and attributes from a parent class. For example, a class called _Animal_ could be subclassed into a class called _Dog_. The animal may have properties such as legs, head, eyes, etc., and functions like walk, run, eat, etc. A dog would walk differently than other animals, and therefore its walk method could be __overridden__ to provide dog-specific instructions for walking. __Subclassing__ is a form of __inheritance__.

#### Object

> In object-oriented programming (OOP), an instance is a specific realization of any object. Formally, "instance" is synonymous with "object" as they are each a particular value (realization), and these may be called an instance object; "instance" emphasizes the distinct identity of the object. The creation of an instance is called instantiation.

> ...An object is an instance of a class, and may be called a class instance or class object; instantiation is then also known as construction.

> ...An object may be varied in a number of ways. Each realized variation of that object is an instance. Each time a program runs, it is an instance of that program. That is, it is a member of a given class that has specified values rather than variables. In a non-programming context, you could think of "dog" as a type and your particular dog as an instance of that class.

#### Property

A property is a container inside the class which can retain some information. A property can be accessible only in class itself, by its subclass, or by everyone (a public vs. private distinction). In essence, a property is a variable which is declared inside the class itself, but not inside any function in that class. Properties can be __variables__ or __constants__.

#### Variable

A location in the computer's memory used to store information. Variables have a type, which tells the computer what kind of information is or will be store there, and also has a name called an _identifier_. The actual piece of information stored in this variable is called the _value_.

#### Constant

Just like a __variable__, except that once a _value_ is set, it cannot be changed during the __runtime__ of the application.

#### Method (or Function)

Methods are functions inside a class. Like properties, methods can also be accessible only by the class, or by other objects. They are a collection of instructions that are executed as a unit. Once these instructions are grouped by the function, they can be __called__ whenever necessary. Thus, they are typically instructions that need to be used repeatedly in the program.

#### Function Call

Used to invoke a function on a particular object. It causes the computer to execute the instructions stored within the function on the object receiving the function call.

#### Runtime

The perspective used to imagine what the program will do when run on a device or in the simulator. Classes become instances or objects) and variables and constants are populated with actual values. Also describes the environment of the program in execution.

#### Design-time

The perspective used when viewing the application in the development environment (Xcode). The source files, storyboard(s) and other resources that make up the application as they exist before compilation and runtime.
## ObjFW Introduction

ObjFW is an alternative class library for cross-platform application development in the Objective-C programming language. It supports a wide selection of platforms both small and large, and boasts a clean, practical design and excellent performance. It does not rely on any code from Apple or GNUStep, and can, in fact, be mixed with those platforms.

Objective-C is an enhanced dialect of the classic C programming language, which is a strict superset of that language: this means that all valid C code is valid Objective-C code, by definition, and that you may use C syntax freely in your own programs without a foreign function interface or any kind of macro system.

This manual will instruct you on the basics of the Objective-C language, the underlying theory and design patterns common in its use, and how they apply to development with the ObjFW framework. It will also cover, in detail, the use of its classes in your application, with notes as to the common usage patterns. It will not teach you to program in C, as it assumes at least a basic familiarity with that language and its related tools.

At no point will this document assume any familiarity with Apple's Cocoa and Foundation libraries, nor with their equivalents in GNUStep. Such familiarity is not necessary to understand or use ObjFW or Objective-C, though it will not cause difficulties either.

## Section One: Overview of Objective-C

Objective-C is a programming language invented in the 1980s as an attempt to meld the object-oriented programming (OOP) technologies of the Smalltalk programming language to the enduring and powerful C programming language, without sacrificing the power or flexibility of either. It begins with C, and welds new syntax atop it to enable message-passing OOP and a host of other features.

Objective-C is supported by both the GCC and Clang compiler families, to different extents. Clang support is much more modern and full-featured, and ObjFW is fully able to take advantage of those features where available, including Automated Reference Counting (ARC) and blocks.

The first thing to note about Objective-C is that it is C - that is, it inherits much of its syntax from C. You have to declare functions and variables before using them, the scalar and structured data types are all the same, etc. With that in mind, this section will concentrate on the features that distinguish Objective-C from C (and from other OOP languages).

First and foremost, Objective-C enforces a style of OOP called "message passing". This is a paradigm under which the programmer does not "invoke methods" - they "send messages" instead. This is more than an academic distinction - exactly which method an object runs when it receives a message is determined only at runtime, and this is a fundamental feature of Objective-C's form of OOP.

Second, Objective-C is a single-inheritance class-based OOP language. This means that every object is an instance of a class (and classes are themselves instances of classes), and that each class inherits from exactly one parent, or "super" class, in a tree of classes which reaches to the root object class, which is called "OFObject" in ObjFW.

Objective-C's OOP syntax is a necessary compromise between the procedural nature of C, which it inherits, and the message-passing syntax of Smalltalk; some OOP languages use the same syntax for access to members of data structures as they do for calling methods, but in Objective-C, the syntax is distinct by design: message sends are enclosed in square brackets, with the identifier of the receiver first, followed by the "selector", a series of words interleaved with parameters in a format which may seem odd to those proficient in other languages, but has very real advantages.

Being a class-based OOP language, Objective-C provides a syntax for creating your own classes. Class definitions are split between an interface, which informs the compiler about the messages a class is prepared to respond to and the properties it makes available, and an implementation, which actually contains the bodies of the methods the class implements. Classes can be extended by subclassing, that is, making a new class that derives from an existing class, or by actually extending an existing class with a category - this includes the ability to extend base system classes in your own application and use those extensions as if they were a part of the system.

Classes can also declare that they implement protocols; a protocol is, essentially, the same as an interface definition, but it is not tied to a specific class. Protocols have their own inheritance tree, as well. When a class declares that it implements a protocol, it tells the compiler to make sure that the class actually implements the properties and methods required by the protocol.

## Section Two: ObjFW at a Glance

## Section Three: Hello, world!

## Section Four: ObjFW in Detail

## Section Five: Design Patterns with ObjFW
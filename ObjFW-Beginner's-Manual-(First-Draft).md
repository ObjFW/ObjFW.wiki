## ObjFW Introduction

ObjFW is an alternative class library for cross-platform application development in the Objective-C programming language. It supports a wide selection of platforms both small and large, and boasts a clean, practical design and excellent performance. It does not rely on any code from Apple or GNUStep, and can, in fact, be mixed with those platforms.

Objective-C is an enhanced dialect of the classic C programming language, which is a strict superset of that language: this means that all valid C code is valid Objective-C code, by definition, and that you may use C syntax freely in your own programs without a foreign function interface or any kind of macro system.

This manual will instruct you on the basics of the Objective-C language, the underlying theory and design patterns common in its use, and how they apply to development with the ObjFW framework. It will also cover, in detail, the use of its classes in your application, with notes as to the common usage patterns. It will not teach you to program in C, as it assumes at least a basic familiarity with that language and its related tools.

At no point will this document assume any familiarity with Apple's Cocoa and Foundation libraries, nor with their equivalents in GNUStep.

## Section One: Objective-C

Objective-C is a programming language invented in the 1980s as an attempt to meld the object-oriented programming (OOP) technologies of the Smalltalk programming language to the enduring and powerful C programming language, without sacrificing the power or flexibility of either. It begins with C, and welds new syntax atop it to enable message-passing OOP and a host of other features.

Objective-C is supported by both the GCC and Clang compiler families, to different extents. Clang support is much more modern and full-featured, and ObjFW is fully able to take advantage of those features where available, including Automated Reference Counting (ARC) and blocks.

The first thing to note about Objective-C is that it is C - that is, it inherits much of its syntax from C. You have to declare functions and variables before using them, the scalar and structured data types are all the same, etc. With that in mind, this section will concentrate on the features that distinguish Objective-C from C (and from other OOP languages).

First and foremost, Objective-C enforces a style of OOP called "message passing". This is a paradigm under which the programmer does not "invoke methods" - they "send messages" instead. This is more than an academic distinction - exactly which method an object runs when it receives a message is determined only at runtime, and this is a fundamental feature of Objective-C's form of OOP.

## Section Two: ObjFW at a Glance

## Section Three: Hello, world!

## Section Four: ObjFW in Detail

## Section Five: Design Patterns with ObjFW
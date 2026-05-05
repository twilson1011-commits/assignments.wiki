# Polymorphism & OOP Concepts (C++)

Polymorphism:
Polymorphism allows objects to take multiple forms.

Inheritance:
Inheritance allows a class to inherit properties and methods from another class.

Overloading:
Overloading = same name but different signature
[![alt](url)](https://www.google.com/url?sa=t&source=web&rct=j&url=https%3A%2F%2Fmedium.com%2Fnerd-for-tech%2Fc-interview-01-oop-virtual-polymorphism-204d8d466087&ved=0CBYQjRxqFwoTCPintdWBoZQDFQAAAAAdAAAAABAG&opi=89978449)
Example:
point p1;
point p2(2,9);
point p3(4,6,9);

^ The above are objects (instances). Creating them is called instantiation.

Friend:
"friend" is a reserved word that allows access to the private section of a class.

Constructor:
A constructor is a function that has the same name as the class and is automatically called when an object is created.

Object:
An object is an instance of a class.

Access Levels:
private   -> only accessible within the class
protected -> accessible in subclasses but not outside
public    -> accessible everywhere

Note:
Subclasses can access protected members, but not private members.

Superclass (Base / Parent Class):
A superclass is the top-level entity in object-oriented programming from which other classes inherit attributes and methods.

- Also called base class or parent class
- Defines common, generalized features
- Promotes code reuse and hierarchical organization

Example:
Vehicle -> superclass of Car

Virtual Functions:
- In the base class, the function is declared with the "virtual" keyword
- In the derived class, the function has the same signature
- "virtual" is optional in the derived class
- "override" (C++11) is recommended for clarity and compiler error checking

Function Overloading:
Function overloading allows functions with the same name as long as they have different signatures.

Method Overriding:
Method overriding is when a derived class rewrites a virtual function from the base class.

Static Keyword:
The "static" keyword maintains the value of a variable across function calls and keeps its scope within the function.
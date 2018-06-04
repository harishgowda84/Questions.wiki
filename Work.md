Cloning
Creating exact copy of the original object.

To copy the state of the object.

2 types of cloning
  Shallow cloning
   Deep cloning

By default, shallow cloning is field by field
If the class contains only primitive members, returned object is independent of original object
If the class contains class members, only object references are copied, hence cloned object and original object are not independent of each other.

In this case, class member should support cloning
If it is not supporting cloning,new member object should be created, all attributes from original object should be copied to new object and this object should be used for setting.


To support cloning,a class should implement cloneable interface and override clone method.

Various ways of cloning
Copy constructors
Serialization
Apache commons

SErialization

18/1/2018

Immutable class
Enums

7/2/2018

Hibernate cache
https://www.journaldev.com/2980/hibernate-ehcache-hibernate-second-level-cache
https://howtodoinjava.com/hibernate/hibernate-ehcache-configuration-tutorial/

HIbernate cascade
Lazy Loading


https://eisapp.persistent.co.in/eis/apps.aspx

default methods

Used for extending functionality of interfaces without breaking the functionality of implemented classes
Helps in avoiding utility classes.
Main reason is to enhance collections api to support lambda expressions
default method cannot override object methods

static methods
 it is a part of the interface
 Implementation classes cannot override static methods
 Helps in avoiding utility classes
 Helps in providing security since implementation classes cannot override static methods
 
Lambdas:
  Enables functional programming
  Readable and concise code, eliminates boiler code
  Easier to use api's and libraries
  Enables support for parallel programming.

Functional vs object oriented programming
  better readable and maintainable code
  another programming paradigm
  
Code in OOP
  everything is an object
  All code block are associated with classes and objects

Functions exists in isolation, not associated with any object.
Function as value







## Code Review checklist
##  

* Code should meet functional requirements.
* Functionality is implemented in a simple, maintainable, and reusable manner.
* Code should be readable
*  Use intention revealing names
*   Classes/Functions should be small and do one thing
* Function should not take too many parameters.
* Code to interface as opposed to implementation
*   Avoid duplication in the code.
*   Code formatting is applied
*   Use exceptions instead of return code
*   Do not return null
* Write thread-safe code with proper synchronization and use of immutable objects.
* Use of the new concurrency libraries 
*   Make class final if not used for inheritance
*   Minimise accessibility of classes and members
*   Input to the system should be checked for valid type and range.Write fail-fast code by validating the input parameters.
*   Release resources in all cases.
*   Donot log sensitive information.
* Don’t let sensitive information like file paths, server names, host names, etc escape via exceptions.
*   Avoid exposing constructors of sensitive classes.
*   Avoid creating unnecessary objects
*   Return empty arrays or collections instead of null
*   In public classes use getters , not fields.
*   Use enums instead of fixed constants.
*   Valid Junit test cases should be written for both positive and negative test cases.
* Favor using well proven frameworks and libraries as opposed to reinventing the wheel by writing your own.
* Externalize configuration data in a .properties file. Sensitive information like password must be encrypted.
* Delete commented/unused code.


  




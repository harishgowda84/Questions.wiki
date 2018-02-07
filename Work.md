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
 




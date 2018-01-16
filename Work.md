Cloning
Creating exact copy of the original object.

To copy the state of the object.

2 types of cloning
  Shallow cloning
   Deep cloning

By default, shallow cloning is field by field
If the class contains only primitive members, returned object is independent of original object
If the class contains class members, class member should support cloning

To support cloning,a class should implement cloneable interface and override clone method




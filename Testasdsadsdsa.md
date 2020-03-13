sad
saddsdsadsadsadasdsadsadsadsadsad
/*
Javascript is a prototype based language

This is one of the difficult concept to grasp.

Once you understand the basics, it will be like walk in the park for you.

Let's understand the building blocks!

Prototype object for each Javascript object

Every Javascript object has a prototype object.

Let's create a simple object

let person = {};

Note we have not added any properties or method to it.

Prototype object itself do not have any other prototype object(inner object)

Once we add properties and method to it, it is added at object level
not at the prototype level.

Let check array object which has 

let numbers =[];

For array , we have prototype object

Within the prototype object we have all the built-in array methods for use

This is important!

Prototype object itself have prototype object

This is called prototype chaining.

Chain will end will Object Prototype

At the end of the prototype chain we have Object prototype.

All objects in Javascript inherit the properties and methods of object


How to get prototype of an object

We can use Object.getPrototypeOf(obj) to get prototype of an object

We can also use __proto__ property to access prototype object but it is not recommended

It is not present in very modern browser.

Here I am using it only for demonstration purpose.


Access prototype properties and methods

If we try to access properties or methods of an object,
first it is searched at the object level.

If it is not found at object level, then we search it in prototype object.

If it is still not found we search at the prototype object of the prototype.

This searching continues till the end of prototype chain.













*/


let names = [];



console.log(names);



let person = {};

console.log(person);

function Person(name,age){
    this.name=name;
    this.age=age;
}

Person.prototype.greet= function() {
    console.log("I am a person");
}

let jim = new Person('Jim',20);

function Employee(name,age,salary){

   // this.name=name;
   // this.age=age;

    Person.call(this,name,age);
    this.salary=salary;
}

Employee.prototype = Object.create(Person.prototype);
//Employee.prototype.constructor= Employee;
Employee.prototype.hello = function() {
    console.log("I am an employee");
}

let mary = new Employee('Mary',20,1000);
console.log(mary);

function Test(first, last, age, gender, interests) {
  
    // property and method definitions
    this.name = {
      'first': first,
      'last' : last
    };
    this.age = age;
    this.gender = gender;
    //...see link in summary above for full definition
  }

  let person1 = new Test('Bob', 'Smith', 32, 'male', ['music', 'skiing']);
  console.log(person1);
 

sadsadsadsadsa

    Lorem ipsum dolor, sit amet consectetur adipisicing elit. Error magni dolorem laboriosam cum mollitia quidem vero tempore, laborum maxime debitis neque dolores quia voluptas. Sequi error unde atque qui? Hic asperiores eveniet perspiciatis ea, sequi cumque necessitatibus quasi tempore inventore exercitationem natus id ratione provident quam recusandae distinctio dignissimos dolor pariatur nisi sapiente quas? Maiores molestiae officiis voluptates quaerat reiciendis amet adipisci dolor praesentium animi distinctio! Laboriosam, possimus. Sunt id aut error, officiis, molestiae rerum facere minima veritatis, debitis dolorem quos commodi accusantium. Distinctio voluptates nostrum ducimus tempora quae excepturi vero provident quod, hic ratione obcaecati id blanditiis voluptate? Ducimus?


/*
Introduction to object

 Object in Javascript is collection of properties. Each property is an association
 between a key and value

 Key and value is separated by a colon

 Values can be string,number,array,function(known as method).

 Objects are used to represent real-time entities in the world

 Object can be a blog,person,account,car,phone etc.

 Just like real time objects, we have properties and methods in Javascript Object

 Javascript itself have many built-in objects like String,Math,Date etc


Creating a object

Using object literal

We can create a empty object using {}

let employee = {};

This object has no properties or methods.

It is of no use until we add properties and methods to it.

Let's create a simple object using object literal

let employee = {
    name: 'Tim',
    age:30,
    city:'New York'  
}

Using Object constructor

We can create an object using new keyword

let employee = new Object();

This notation is less used for object creation.

Mostly, developers use object literal for object creation.


Methods in Objects

Object can have function as value for a given key

In object context, it is called as an method

Method can access object property using this object

this in an object method refers to the current enclosing object

let employee = {
    name: 'Tim',
    age:30,
    city:'New York',
    printDetails: function(){
        console.log(`My name is ${this.name} and my age is ${this.age}`);
    }
}

employee.printDetails();

The above method printDetails() get handle to enclosing object from which we 
can access object properties

If we are using arrow function instead of normal function, this object will refer
to global window object hence we will not be able to access object properties


Accessing object properties and methods

Once we create object we need to access their properties for our business logic

There are 2 ways of accessing object properties

Dot notation
Bracket notation 

Dot notation
  Properties of the object can be accessed using 
    object.property

To access age of the employee object we can use

console.log(employee.age);

console.log(employee.city);

Bracket notation:

  We can access properties using bracket notation which contain property key
  within single quotes ''

  console.log(employee['name']);

  We use  bracket notation if we need to access object property using a variable
  in the logic or a special character is present in the key

  let place ='city';
  console.log(employee[place]);

Setting object properties

We can modify the object properties once they are created using a assignment operation

employee.age=40;
console.log(employee.age);


Removing object properties

Deletion of object property is done using delete keyword

Mention the property to be deleted after delete keyword

Let's say you want to delete city property from the object

delete employee.city;

console.log(employee);


Looping through object properties

For iterating properties of object we have built-in for...in loop.

We can use for...in loop for traversing through all properties of an object

console.log("========Employee details=======");
for(let element in employee){
    console.log(element);
}
console.log("================================");



Comparing objects

Two objects are not equal even if they have same properties

let employee = {
    name: 'Tim',
    age:30,
    city:'New York',
    printDetails: function(){
        console.log(`My name is ${this.name} and my age is ${this.age}`);
    }
}


let newEmployee = {
    name: 'Tim',
    age:30,
    city:'New York',
    printDetails: function(){
        console.log(`My name is ${this.name} and my age is ${this.age}`);
    }
}

console.log(employee===newEmployee); //false


Same object reference will return true

let newEmployee=employee;
console.log(employee===newEmployee); //true

*/


let employee = {
    name: 'Tim',
    age:30,
    city:'New York',
    printDetails: function(){
        console.log(`My name is ${this.name} and my age is ${this.age}`);
    }
}

console.log(employee);

console.log(employee.name);

employee.age=40;

console.log(employee.age);

console.log(employee['name']);

let place ='city';

console.log(employee[place]);


delete employee.city;

console.log(employee);

employee.printDetails();

console.log("========Employee details=======");
for(let element in employee){
    console.log(element);
}
console.log("================================");


let newEmployee = employee;

console.log(employee===newEmployee);


    Lorem ipsum dolor, sit amet consectetur adipisicing elit. Error magni dolorem laboriosam cum mollitia quidem vero tempore, laborum maxime debitis neque dolores quia voluptas. Sequi error unde atque qui? Hic asperiores eveniet perspiciatis ea, sequi cumque necessitatibus quasi tempore inventore exercitationem natus id ratione provident quam recusandae distinctio dignissimos dolor pariatur nisi sapiente quas? Maiores molestiae officiis voluptates quaerat reiciendis amet adipisci dolor praesentium animi distinctio! Laboriosam, possimus. Sunt id aut error, officiis, molestiae rerum facere minima veritatis, debitis dolorem quos commodi accusantium. Distinctio voluptates nostrum ducimus tempora quae excepturi vero provident quod, hic ratione obcaecati id blanditiis voluptate? Ducimus?


testing
Typescript takes a object-oriented class style for solving real world problems.
Let's started with a simple example.
Create a bare bone class to understand the syntax.
class Employee {    
}

var emp = new Employee();
console.log(emp);
Class can be defined using a class keyword just like in programming languages like Java.
Assign it to a variable using new keyword
Output is:
Employee {}
Member variables for Typescript class
You can member variables to class.
Either you define them without any type or with types
class Employee {    
    empid: number;
    empname: string;
}

var emp = new Employee();
emp.empid=1;
emp.empname='Harish';
console.log(emp);
After creating class , we can create object and assign values to the variables.
Output:
Employee { empid: 1, empname: 'Harish' }
Constructors in Typescript
Instead of assigning values after creating the object, we can initialise the values during object creation by using constructors
Like in other object oriented programming languages we can use them to intialise object values.
class Employee {    
    empid: number;
    empname: string;

    constructor(empid:number, empname: string){
        this.empid=empid;
        this.empname=empname;
    }
}

var emp = new Employee(1,'Harish');
console.log(emp);
You can create constructor using keyword constructor and mentioning the datatypes in the arguments. There is no need to mention class name while defining constructor.
Output
Employee { empid: 1, empname: 'Harish' }
Methods in Typescript
We can write methods in classes for applying business logic or for getting values from the variables.
Example:
We create a simple greet() method which will just return the message by using member variable value. To access member variable we use this keyword.
class Employee {    
    empid: number;
    empname: string;

    greet(){
        return "I am "+this.empname;
    }

    constructor(empid:number, empname: string){
        this.empid=empid;
        this.empname=empname;
    }
}

var emp = new Employee(1,'Harish');
console.log(emp.greet());
Output:
I am Harish


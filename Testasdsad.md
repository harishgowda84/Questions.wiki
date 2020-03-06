sfdsadasdsadsadasdasdasd
/*

Maps are used for storing collection of
key pair values.

Unlike object, key and values can be of any type
Insertion order of elements added in map are maintained

Map object iterates elements in its insertion order


Creating a map

Map can be created using new Map() syntax

let cities = new Map();

To add elements to the map we can use set method on the object

cities.set("1","New York");
cities.set("2","Boston");

Another way of initialising map is using array of array that contain 2 values

let names = new Map([
    ["Jim","1000"],
    ["Mary","2000"],
    ["Tim","5000"],
]);

console.log(names);

Iterating from Map

We can iterate in map using for of loop or spread operator

Using for of loop


for(let element of map){
    console.log(element);
}

Using built-in forEach method

let cities = new Map();

cities.set("1","New York");
cities.set("2","Boston");

cities.forEach(function(value,key){
    console.log(`The key is ${key} and value is ${value}`);
});


//To get value from the map

We can get value from the map using get() method

let names = new Map([
    ["Jim","1000"],
    ["Mary","2000"],
    ["Tim","5000"],
]);

console.log(names.get("Mary"));

Deleting entries from the map

We can delete entries from the map using delete() method
To delete we need to specify the key of the entry


let names = new Map([
    ["Jim","1000"],
    ["Mary","2000"],
    ["Tim","5000"],
]);

names.delete("Tim");
console.log(names);



To check if element is present in the map we need to use has method

has() method returns true if element is present in the map

let names = new Map([
    ["Jim","1000"],
    ["Mary","2000"],
    ["Tim","5000"],
]);


console.log(names.has("Mary"));



Keys:

We can get all keys of an map using keys() method on the map

let names = new Map([
    ["Jim","1000"],
    ["Mary","2000"],
    ["Tim","5000"],
]);

console.log(names);

console.log(names.keys());

keys() return a MapIterator which we can use to iterate through elements
using for of method

Values:

To get all the values from the map we can use values() method

let names = new Map([
    ["Jim","1000"],
    ["Mary","2000"],
    ["Tim","5000"],
]);

console.log(names);

console.log(names.values());


Entries:

It returns array of key/value pairs

let names = new Map([
    ["Jim","1000"],
    ["Mary","2000"],
    ["Tim","5000"],
]);


console.log(names.entries());

for (const entry of names.entries()) {
    console.log(entry);
  }

Difference between object and Map



*/

let cities = new Map();

cities.set("1","New York");
cities.set("2","Boston");

console.log(cities);

for(let element of cities){
    console.log(element[0]);
}

cities.forEach(function(value,key){
    console.log(`The key is ${key} and value is ${value}`);
})

let names = new Map([
    ["Jim","1000"],
    ["Mary","2000"],
    ["Tim","5000"],
]);


console.log(names.entries());

asdasdasdasdasdasa





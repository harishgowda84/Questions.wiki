Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce eu mi commodo, viverra libero nec, feugiat turpis. Mauris sit amet arcu vestibulum, lobortis ipsum id, feugiat lorem. Donec est justo, sagittis ac libero nec, imperdiet rhoncus lacus. Proin scelerisque ligula nec ullamcorper elementum. Aliquam efficitur mi eu lacinia efficitur. Duis blandit dignissim eleifend. In hac habitasse platea dictumst.

Vestibulum ut varius lorem. Nullam eleifend tristique dictum. Praesent efficitur ligula ut nisl rutrum finibus. Fusce quis tellus non lorem fringilla rhoncus. Etiam mollis mi in libero mollis pretium. Phasellus porttitor nulla diam, sed molestie tellus sodales a. Donec est purus, porta eu ligula eu, molestie facilisis sapien.

Maecenas pretium dapibus sem et dictum. Suspendisse dictum, enim ut fermentum lacinia, ipsum risus sodales ipsum, eu lacinia lectus augue id quam. Donec dictum finibus justo sed sollicitudin. Nullam fermentum interdum metus. Ut malesuada nisl ante, a facilisis mauris viverra ut. Aliquam erat volutpat. Vestibulum ultricies luctus ipsum, vitae tincidunt neque feugiat ut.

Nullam tempor dapibus tellus, pellentesque facilisis felis. Vestibulum sed pretium sapien, id porta dolor. Maecenas quis luctus nisl. Etiam commodo tempus lacus, sed hendrerit est. Duis nec ornare nulla, id rhoncus quam. Donec id egestas tortor. Quisque molestie felis auctor tristique suscipit. Nulla facilisi. Nulla ornare fringilla dui, id consectetur felis bibendum facilisis. Cras fermentum nec elit quis fermentum. Quisque aliquet dapibus facilisis. Maecenas at feugiat purus. Maecenas dictum, lorem eu faucibus maximus, diam purus tincidunt nisl, quis sollicitudin dui augue non orci. Pellentesque et metus vel leo convallis porta at in tellus. Fusce ut odio vel velit pretium blandit.

Integer neque velit, gravida a molestie sed, euismod ultrices diam. Donec eget mi quis lectus elementum vulputate vitae id felis. Cras non urna magna. Sed ac mi vel erat maximus vestibulum ut at justo. In rhoncus sem accumsan mi fringilla suscipit. Sed at felis at odio rhoncus posuere. Ut quis interdum turpis. Nulla facilisi. Nulla elementum, nisl ut porta varius, leo nisl aliquam leo, sit amet viverra ligula odio eget nulla. Aenean eu ante in arcu lobortis scelerisque. Aliquam neque libero, tempor non nibh quis, dapibus cursus nunc. Etiam eleifend varius felis eu mattis.


Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce eu mi commodo, viverra libero nec, feugiat turpis. Mauris sit amet arcu vestibulum, lobortis ipsum id, feugiat lorem. Donec est justo, sagittis ac libero nec, imperdiet rhoncus lacus. Proin scelerisque ligula nec ullamcorper elementum. Aliquam efficitur mi eu lacinia efficitur. Duis blandit dignissim eleifend. In hac habitasse platea dictumst.

Vestibulum ut varius lorem. Nullam eleifend tristique dictum. Praesent efficitur ligula ut nisl rutrum finibus. Fusce quis tellus non lorem fringilla rhoncus. Etiam mollis mi in libero mollis pretium. Phasellus porttitor nulla diam, sed molestie tellus sodales a. Donec est purus, porta eu ligula eu, molestie facilisis sapien.

Maecenas pretium dapibus sem et dictum. Suspendisse dictum, enim ut fermentum lacinia, ipsum risus sodales ipsum, eu lacinia lectus augue id quam. Donec dictum finibus justo sed sollicitudin. Nullam fermentum interdum metus. Ut malesuada nisl ante, a facilisis mauris viverra ut. Aliquam erat volutpat. Vestibulum ultricies luctus ipsum, vitae tincidunt neque feugiat ut.

Nullam tempor dapibus tellus, pellentesque facilisis felis. Vestibulum sed pretium sapien, id porta dolor. Maecenas quis luctus nisl. Etiam commodo tempus lacus, sed hendrerit est. Duis nec ornare nulla, id rhoncus quam. Donec id egestas tortor. Quisque molestie felis auctor tristique suscipit. Nulla facilisi. Nulla ornare fringilla dui, id consectetur felis bibendum facilisis. Cras fermentum nec elit quis fermentum. Quisque aliquet dapibus facilisis. Maecenas at feugiat purus. Maecenas dictum, lorem eu faucibus maximus, diam purus tincidunt nisl, quis sollicitudin dui augue non orci. Pellentesque et metus vel leo convallis porta at in tellus. Fusce ut odio vel velit pretium blandit.



//test





//Template literals

//What is template literals?
//Template literals are string literals that allow embedded
//expression inside it

/*
How to define template literals?
Template literals are defined by back ticks.
It appears above your TAB key or below ESC key.
Traditionally string literals are defined by single quotes or double 
quotes, but for template literals it is different.

Here give example of traditional strings and template literals

*/

const health ='I am fine';

console.log(health);

const urgent= `Call doctor`;

console.log(urgent);


/*
Multiline strings.
To create a multiline string we need to add new line characters.
But with template literals we can simply enter in new line without mentioning
any new line characters
Traditionally we add new line characters as shown in below example
*/



/* const weather= 'It is raining heavily here.\n Please be careful';
console.log(weather); */

/*

With template literals we can simply add back ticks
and enter content in new line
*/ 
const weather= `It is raining heavily here.


 Please be careful`;
console.log(weather);

/*

Embedded expression interpolation

We can add expression within the template literal using ${}
Let's say we want to add numbers 


*/
let a =10;
let b=20;

console.log(`Addition is ${a+b}`);

/*
Similarly we can use expressions to concatenate string as shown below

*/


let firstName = 'Tim';
let lastName = 'Jones';

console.log(firstName + ' '+lastName);

console.log(`My name is ${firstName} ${lastName}`);


//Template literals with html

/*
Template literals can be used by adding dynamic content 
to the html. This improves code readability.

Let's take a example

We have below
<div id="result"></div> in html

*/

const person = {
  name:'Jim',
  age:20,
  hobbies :["singing","reading","swimming"]
}

let result = document.getElementById("result");

result.innerHTML= `
Person name:<h2>${person.name}</h2>
Person age:<h2>${person.age}</h2>
`;

/*
In above example. we can use tags with expressions
and present content in multline without using any special
characters.
*/

//Nested template literals

/*
We can nest template literals within each other
Continuing with above example.
Let' say we want to list all hobbies in a list
*/

result.innerHTML= `
Person name:<h2>${person.name}</h2>
Person age:<h2>${person.age}</h2>
Hobbies are:
<ul>${person.hobbies.map( item =>  {
  return `<li>${item}</li>`
}).join("")}</ul>
`;


//New String methods

let message ='Hello World ';
console.log(message.startsWith('World',6));
console.log(message.endsWith('Hello',5));
console.log(message.repeat(2));

//Tagged Template literals

/*

Template literals which contains string and expression can be separated
to perform operartions.
To do this, we need to pass template literals 
to function as arguments.

Calling function with template literals is unique
functionname'template literals'

Here we donot enclose template literals within closed brackets

First argument of function contains array of string.

Second argument( we can use rest operator here) contains all the embedded 
expressions

Below function takes numbers in template literals from second
arguments and calculates the sum of the number using reduce function



*/

function printNumbers(strings,...args){
  console.log(strings);
  console.log(args);
  
  let total = args.reduce((acc,curr) => {
    acc+=curr;
    return acc;
  },0);

  console.log(total);
}
let num1=10;
let num2=20;
printNumbers`Numbers sent are ${num1} ${num2}`;

let fullName =getName`My name is ${firstName} ${lastName}`;

function getName(fullName,...args){
   
    let updatedText= fullName.map( (item,index) => {        
        return `${item}${args[index] || ""} `;
    });

    console.log(updatedText.join(""));
}















Integer neque velit, gravida a molestie sed, euismod ultrices diam. Donec eget mi quis lectus elementum vulputate vitae id felis. Cras non urna magna. Sed ac mi vel erat maximus vestibulum ut at justo. In rhoncus sem accumsan mi fringilla suscipit. Sed at felis at odio rhoncus posuere. Ut quis interdum turpis. Nulla facilisi. Nulla elementum, nisl ut porta 
//


/*
Array.of method is used for creating Array instance
from the number of arguments which are passed.

Below is the traditional way of creating arrays
*/

const veg =['tomato','potatoes'];

/*
In the below example we create array by just passing
arguments
*/
const veges = Array.of('tomato','potatoes');

console.log(veg);
console.log(veges);

/*
Diffenence between creating array using Array.of and Array
constructor

Using Array constructor, specifying single number argument
will create empty array with length equal to single number of 
arguments

Using the same argument with Array.of with create a single
element in the array with length 1
*/

let emptyArray = new Array(10);
console.log(emptyArray);

let e = Array.of(10);
console.log(e);


/*
Some more examples for number.strings,boolean
and objects
*/

console.log(Array.of(1,2,3,4,5));
console.log(Array.of('Apple','Banana','Orange'));
console.log(Array.of(null,null,null));
console.log(Array.of(undefined,undefined,undefined));
console.log(Array.of(true,false,true));
console.log(Array.of(
  {name:'Jim',age:12},
  {name:'Tom',age:35})
);

/*
Array.from can be used to create array objects but it takes
an additional argument called map function.

First agument takes array like objects or objects which are iterable

This map function can be used to iterate through all the elements 
in the array to perform business logic.

In the below example we can split the string into array.
Before inserting elements into the array, map function converts
each element into uppercase character.

Using this strategy we can perform action on the source
before pushing elements into the final array we want.

*/

let name= Array.from('harish', function(item){
  item= item.toUpperCase();
  return item;
});

console.log(name);

/*
Array.from method can be used with nodelist which is iterable.
It can be converted into array using Array.from

 <p class="content">This is text</p>
   <p class="para">Paragraph</p>
*/

let data = document.querySelectorAll("p");

console.log(data);

let updatedData = Array.from(data);

console.log(updatedData);

/*
Using Array.from we have converted Nodelist to an array.
Now we can apply array methods on it which was not possible
using nodelist
*/


let paraContent = updatedData.map(item => {
    item = item.textContent;
    return item;
});

console.log(paraContent);



//
varius, leo nisl aliquam leo, sit amet viverra ligula odio eget nulla. Aenean eu ante in arcu lobortis scelerisque. Aliquam neque libero, tempor non nibh quis, dapibus cursus nunc. Etiam eleifend varius felis eu mattis.
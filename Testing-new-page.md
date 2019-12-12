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

ECMAScript is scripting language specification maintained by ECMA International.
Javascript is a implementaion of ECMAScript

In 2015, it came up with new features which we will discuss here.


//define
var num=100;
console.log(num);

//update
num=200;
console.log(num);

//redefine
var num='hello';
console.log(num);

//For var we can define,update and redefine



//LET

//define
let sides=5;
console.log(sides);

//update
sides=10;
console.log(sides);

//redefine

//let sides=15;
//console.log(sides);

//Uncaught SyntaxError: Identifier 'sides' has already been declared

//CONST

//define
const STATUS = 'OPEN';
console.log(STATUS);

//update
//STATUS='CLOSED';
//console.log(STATUS);

//es6_var.js:42 Uncaught TypeError: Assignment to constant variable.at es6_var.js:42

//redefine

//const STATUS=1;
//console.log(STATUS);

//Uncaught SyntaxError: Identifier 'STATUS' has already been declared


//var is function scoped

//let,const is block scoped

//var is globally scoped

var m=100;

We can access it throughout the program.

Let us check if it is globally accessed by using window object.

console.log(window.m);


//var is function scoped
Variables declared within the function can be used within it.
It cannot be used outside the function, hence it is called functionally scoped

function check(){
    var test='hello';
}
//console.log(test);

//var can lead to bugs

var is not block scoped. Anything you mention in {} can be used outside of the function.
This can led to bugs.

var fruit='orange';

if(true){
    var fruit='mango';
}
console.log(fruit);

//let is not globally scoped
Let is not globally scoped. If you try to access using window object it will be undefined.

let x=20;
const z=30;
console.log(window.x);
console.log(window.z);

//let is function scoped

Just like var, by default let is function scoped.
Anything you assign within function cannot be accessed outside

let season= 'winter';

function weather(){
    let season='summer';
}

console.log(season);

//let is block scoped

Unlike var, let is block scoped. All variables declared within the block are not accessed outside.
This will eliminate lot of bugs and help in debugging of code.

let language='java';

if(true){
    let language='net';
}
console.log(language);

//const is not globally scoped

const NO_OF_FLOORS =5

console.log(NO_OF_FLOORS);

//Let us try to access it globally

console.log(window.NO_OF_FLOORS);

//It is undefined

//const is function scoped

const COINS =10;

function checkCoins(){
    const COINS=20;
}

console.log(COINS);

// const is block scoped

const TREES= 12;

if(true){
    const TREES=15;
}

console.log(TREES);


//Hoisting of var

console.log(colors);
var colors=['blue','pink'];

//If we try to access variable before declaration, it will
//be undefined 


//Hoisting of let

console.log(content);
let content='this is a content';

// If we try to access let variables before
//declaration it will give reference error as below

//Uncaught ReferenceError: Cannot access 'content' before initialization

//Hoisting of const


console.log(BIRD);
const BIRD='sparrow';

// If we try to access const variables before
//declaration it will give reference error as below


//es6_var.js:162 Uncaught ReferenceError: Cannot access 'BIRD' before initialization


//test










Integer neque velit, gravida a molestie sed, euismod ultrices diam. Donec eget mi quis lectus elementum vulputate vitae id felis. Cras non urna magna. Sed ac mi vel erat maximus vestibulum ut at justo. In rhoncus sem accumsan mi fringilla suscipit. Sed at felis at odio rhoncus posuere. Ut quis interdum turpis. Nulla facilisi. Nulla elementum, nisl ut porta varius, leo nisl aliquam leo, sit amet viverra ligula odio eget nulla. Aenean eu ante in arcu lobortis scelerisque. Aliquam neque libero, tempor non nibh quis, dapibus cursus nunc. Etiam eleifend varius felis eu mattis.
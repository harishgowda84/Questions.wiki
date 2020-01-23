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



/*

To understand how to access DOM elements, please refer this article.
It gives introduction to DOM to how to access elements by id,class,tags
querySelector and querySelectorAll

To traverse a DOM first we need to understand the basics

DOM is like a tree of node with document as the root with other node as
children.

Traversal happens from root node to various branches back and forth.

We may need to traverse to changes styles, add elements, change attributes, 
remove attributes etc

In this tutorial you will learn basics of all nodes, how to traverse between them.

Before moving forward we must understand basics of nodes

Let's start with the root node itself

ROOT node:

What is the root node?
It is the top level node of the DOM. Document is the root node.
Document belongs to window object.

Consider below html add html here

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Document</title>
  
</head>
<body>

    <p id="content">Fruit's website</p>

    <ul id="fruits">
        <li class="item">Apple</li>
        <li class="item">Orange</li>
        <li class="item">Grapes</li>
        <li class="item">Mango</li>
    </ul>
    
    <script src="traversedom.js"></script>
</body>
</html>
 
*/

console.log(document);


/*
  Document object itself has many properties as shown below

*/

console.log(document.documentElement);
console.log(document.head);
console.log(document.body);
console.log(document.URL);

/*
  Having handle to document object operation helps you to manipulate the entire document or it's children
*/

let p = document.querySelector(".item");

/*

Parent node: 

Parent node is node which is one level above others.

To get parent node for a node using below properties

Syntax is:

node.parentNode
node.parentElement

Give some examples here with diagram across various levels.

Comment nodes and text nodes cannot be parent of a node.
Only element node can be a parent.


*/
console.log(p);
console.log(p.parentNode);
console.log(p.parentElement);

/*
Children Node

Parent node can have many childrens. Children nodes are one level below
the hierarchy

We can use below properties to get childrens for a node

*/

let fruits = document.getElementById("fruits");

console.log(fruits);

console.log(fruits.childNodes);

/*
  childNodes will return all nodes including element ,comment and text
  Since there exists a space between <ul> and <li> due to identation 
  of the code, javascript consider them as text node and will include them
  in the result

  firstChild: This will return the first node. It can be a text node,
  element node or comment node

  Give examples with screenshot here

  lastChild: This will return the last node. It can be a text,element or commment node



  Give examples with screenshot

  Above 3 properties of the node are used for node traversal of any type
  It is not restricted to only element node.



*/

/*

Most of the time we will be interested only in element nodes to DOM traversal
Using childNodes,firstChild,lastChild is cumbersome as it does not give
back only lement nodes

To solve this problem we have 

children property

node.children

This will return all children which are element nodes.

We can traverse all elements to apply our logic


*/

console.log(fruits.children);

/*

firstChildElement

To get first child which is element node we can use 

node.firstChildElement
Give examples with screenshot

lastChildElement
To get last child which is element node we can use 

node.lastChildElement
Give examples with screenshot

*/


/*
Sibling of any node are nodes which are in the same level of tree hierarchy.

Generally all children of a parent can be considered as a parent.

Siblings need not be of the same type.

Element node can be sibling to a text node or comment node and vice versa

Just like for children we had properties for traversal for any type of node
we have property to get siblings of any type

previousSibling:

Syntax:

node.previousSibling
  This will return  previous sibling node(node which precedes) whether it is element,text or
  comment node

  Give example with screen shot

nextSibling

Syntax:

node.nextSibling
  This will return  next sibling node(node which follows) whether it is element,text or
  comment node

  Give example with screen shot


previousElementSibling:

Syntax:

node.previousElementSibling
  This will return  previous sibling element node(node which precedes)
  Give example with screen shot

nextElementSibling

Syntax:

node.nextElementSibling
  This will return  next sibling element node(node which follows)
  Give example with screen shot



Summary:

In this blog we covered what are different types of node,how to traverse
node through root, parent , children and siblings




*/



varius, leo nisl aliquam leo, sit amet viverra ligula odio eget nulla. Aenean eu ante in arcu lobortis scelerisque. Aliquam neque libero, tempor non nibh quis, dapibus cursus nunc. Etiam eleifend varius felis eu mattis.
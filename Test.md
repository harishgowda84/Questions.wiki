sadlsalkdjalsdkjalkasjd

/*
In this tutorial you will learn how to create nodes, add them and remove
them from the DOM. Apart from knowing how to traverse a DOM, you need to understand
how to manipulate them!

This tutorial is divided into 3 sections

First Section will deal how to create elements in DOM on the fly
Second section will deal how to add them in DOM
Third section will deal how to remove them from the DOM

Let's get started!

Creating a node

As we know there are 3 types of nodes. 
    1)Element node
    2)Text Node
    3)Comment node

    Before that let us consider that we have following html content

    <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Document</title>
  
</head>
<body>

    <p>Fruits</p>

    <ul id="fruits">
            <li>Grapes</li>
            <li>Orange</li>
    </ul>
    
    <script src="changeDOM.js"></script>
</body>
</html>

1) Creating a element node

We can create a element node by using below syntax

document.createElement(<element>)

let apple = document.createElement("li");

element.textContent="<Content>";

This will add content to the node to be visible on the page
apple.textContent="Apple";

Combination of createElement and textContent will create a element
to be used in the body of the html page.



2)Creating a text node

We can create a text node by using 

document.createTextNode("text");

This will simply create a text within your html page.
This is not a html element.

Adding nodes to DOM

In previous examples, we have understood how to create elements.
Here we will focus on adding those elements to the DOM.

When we building a dynamic website, we need to add elements in the DOM
based on certain conditions.

We can use following methods to add elements in DOM

appendchild()
    This method will add node as a last element to the parent node

    Syntax:

    parentNode.appendChild(newNode);


    In the below example, we will get handle to <ul> element which is
    parent node.

    We will create 2 <li> elements and add them to parent element

    
  let fruits = document.getElementById("fruits");

  let apple = document.createElement("li");
  apple.textContent="Apple";

    let banana = document.createElement("li");
    banana.textContent="Banana";

    fruits.appendChild(apple);
    fruits.appendChild(banana);

    You can see that both <li> elements have been added to the page

Let's day we want to add element to the end of the document

We will create a footer element.

To add to the end of the body we need to get access to the handle
of body using
    document.body

let footer = document.createElement("p");
footer.textContent="Thanks for visiting this website!";


document.body.appendChild(footer);

insertBefore():

  appendChild() method add element to the end of the parent.
  Suppose we want to add element anywhere in the hierarchy.
  This is where insertBefore() comes handy

  Syntax:
    parentNode.insertBefore(newNode,siblingNode);

Now let's day we want to add element just before the last element

We will create a new element <li>.
Get handle to last element of the parent using

fruits.lastElementChild
Code:

let chickoo = document.createElement("li");
chickoo.textContent="Chickoo";

fruits.insertBefore(chickoo,fruits.lastElementChild);

You can see our element is added just before the last element

replaceChild()
  This method will be used when we want to replace the existing element
  in the parent node

  Syntax:

  parentNode.replaceChild(newNode,nodeToBeReplaced);


  Let create a node which needs to be replaced

  let papaya = document.createElement("li");
  papaya.textContent="Papaya";

  fruits.replaceChild(papaya,fruits.children[1]);

Removing node:

You can remove elements from the DOM dynamically.

There are 2 methods available

removeChild()
  
    This method can be used to remove elements from the parent

    Syntax:

    parentNode.removeChild(childNodeTobeRemoved);


    Let's say we want to remove the last child from the list

    Let's get handle to the parentElement.

    let fruits = document.getElementById("fruits");
    fruits.removeChild(fruits.lastElementChild);

    You can see that last element is removed

    remove()

      Using remove() method we can directly remove the node without parent
      reference

      Syntax:

      nodeToBeRemoved.remove();

      We can directly get handle to the node to be removed

      In the below example we are deleting the first element of the fruits
      list.
  
      fruits.firstElementChild.remove();


*/


let fruits = document.getElementById("fruits");

let apple = document.createElement("li");
apple.textContent="Apple";

let banana = document.createElement("li");
banana.textContent="Banana";

fruits.appendChild(apple);
fruits.appendChild(banana);

let chickoo = document.createElement("li");
chickoo.textContent="Chickoo";

fruits.insertBefore(chickoo,fruits.lastElementChild);


let papaya = document.createElement("li");
papaya.textContent="Papaya";

fruits.replaceChild(papaya,fruits.children[1]);


let content = document.createElement("h1");
content.textContent="This is a fruits website";


//console.log(document.body.firstElementChild);


document.body.insertBefore(content,document.body.firstElementChild);


let footer = document.createElement("p");
footer.textContent="Thanks for visiting this website!";


document.body.appendChild(footer);

fruits.removeChild(fruits.lastElementChild);

fruits.firstElementChild.remove();

adasldhaslkdalskdaskldhasdasdhlakdsadsadasdasdasdasdasdasdasdasdasdasdasdasdas


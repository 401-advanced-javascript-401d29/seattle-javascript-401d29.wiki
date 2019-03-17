# NOTES - INHERITANCE
[Resource Link](https://medium.com/javascript-scene/3-different-kinds-of-prototypal-inheritance-es6-edition-32d777fa16c9)

## Inheritance
[Link to MDN](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/Inheritance)
[Reference Article on Codeburst](https://codeburst.io/javascript-inheritance-25fe61ab9f85)
Is a mechanism in which one object acquires all the properties and behaviors of another object. In javascript this is accomplished using prototypes.

## Delegation/Differential Inheritance
New objects first check for their own properties but afterwards they will continue to look for the specified prototype chain. This is called method delegation. It preserves resources by allowing methods(prototypes) to be shared by multiple objects as needed.

##Concatenative Inheritance/Cloning/Mixins
The process of copying the properties from one object to another, without retaining a reference between the two objects.

## Functional Inheritance
Functional inheritance uses a factory function and then tacks on new properties using concatenative inheritance.

## Delegation (Delegate Prototypes) 
An object that serves as the base for another object.

# Notes - Objects
[Link to Resource](https://github.com/getify/You-Dont-Know-JS/blob/master/this%20%26%20object%20prototypes/ch3.md)

## Object Literal Syntax
The object containing key value pairs. Allows you to add multiple key: value pairs at once.

## Constructed Object Syntax
Declares a function as a variable and then adds properties one by one by calling the function. It is unusual to commonly use this method.

## Types 
* string
* number
* boolean
* null
* undefined
* object

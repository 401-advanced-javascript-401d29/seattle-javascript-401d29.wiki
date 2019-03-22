Linked list reading notes

NOTE TO SELF - go retrieve images and refactor for simplicity and appearance.

SOURCE: https://medium.com/basecs/whats-a-linked-list-anyway-part-1-d8b7e6508b9d

Linked Lists are linear data structures - there is a sequence and an order to how they are constructed and traversed

We can think of a linear data structure like a game of hopscotch: in order to get to the end of the list, we have to go through all of the items in the list in order, or sequentially. Linear structures, however, are the opposite of non-linear structures. In non-linear data structures, items don’t have to be arranged in order, which means that we could traverse the data structure non-sequentially.

https://cdn-images-1.medium.com/max/1600/1*Xokk6XOjWyIGCBujkJsCzQ.jpeg

Similarly, when we use arrays in our code, we’re implementing a linear data structure! It can be helpful to think of arrays and linked lists as being similar in the way that we sequence data. In both of these structures, order matters. But what makes arrays and linked lists different?

When an array is created, it needs a certain amount of memory. If we had 7 letters that we needed to store in an array, we would need 7 bytes of memory to represent that array. But, we’d need all of that memory in one contiguous block. That is to say, our computer would need to locate 7 bytes of memory that was free, one byte next to the another, all together, in one place.

On the other hand, when a linked list is born, it doesn’t need 7 bytes of memory all in one place. One byte could live somewhere, while the next byte could be stored in another place in memory altogether! Linked lists don’t need to take up a single block of memory; instead, the memory that they use can be scattered throughout.

https://cdn-images-1.medium.com/max/1600/1*G43FVT5xJ1n1QDKVNZUxXQ.jpeg

a dynamic data structure can shrink and grow in memory. It doesn’t need a set amount of memory to be allocated in order to exist, and its size and shape can change, and the amount of memory it needs can change as well.

A linked list is made up of a series of nodes, which are the elements of the list.

The starting point of the list is a reference to the first node, which is referred to as the head. Nearly all linked lists must have a head, because this is effectively the only entry point to the list and all of its elements, and without it, you wouldn’t know where to start! The end of the list isn’t a node, but rather a node that points to null, or an empty value.


￼


A single node is also pretty simple. It has just two parts: data, or the information that the node contains, and a reference to the next node.
If we can wrap our heads around this, then we’re halfway there. The way that nodes work is super important, and super powerful, and could be summarized as this:

A node only knows about what data it contains, and who its neighbor is.

Because a single node has the “address” or a reference to the next node, they don’t need to live right next to one another, the way that the elements have to in an array.

Singly linked lists are the simplest type of linked list, based solely on the fact that they only go in one direction. There is a single track that we can traverse the list in; we start at the head node, and traverse from the root until the last node, which will end at an empty null value.

But just as a node can reference its subsequent neighbor node, it can also have a reference pointer to its preceding node, too! This is what we call a doubly linked list, because there are two references contained within each node: a reference to the next node, as well as the previous node. This can be helpful if we wanted to be able to traverse our data structure not just in a single track or direction, but also backwards, too.

https://cdn-images-1.medium.com/max/1600/1*AeMDLFUjR0w0J4n8CP4H6g.jpeg

A circular linked list is a little odd in that it doesn’t end with a node pointing to a null value. Instead, it has a node that acts as the tail of the list (rather than the conventional head node), and the node after the tail node is the beginning of the list. This organization structure makes it really easy to add something to the end of the list, because you can begin traversing it at the tail node, as the first element and last element point to one another. Circular linked lists can start to get really crazy because we can turn both a singly linked list and a doubly linked list into a circular linked list!

SOURCE https://medium.com/basecs/whats-a-linked-list-anyway-part-2-131d96f71996

What is Big O?
Big O Notation is a way of evaluating the performance of an algorithm.

There are two major points to consider when thinking about how an algorithm performs: how much time it requires at runtime given how much time and memory it needs.

One way to think about Big O notation is a way to express the amount of time that a function, action, or algorithm takes to run based on how many elements we pass to that function.

For example, if we have a list of the number 1–10, and we wanted to write an algorithm that multiplied each number by 10, we’d think about how much time that algorithm would take to multiply ten numbers. But what if instead of ten numbers, we had ten thousand? Or a million? Or tens of millions? That’s exactly what Big O Notation takes into account: the speed and efficiency with which something functions when its input grows to be any (crazy big!) size.

RECOMMENDED RESOURCE
https://www.interviewcake.com/article/java/big-o-notation-time-and-space-complexity

Some external factors affect the time it takes for a function to run: the speed of the processor, what else the computer is running, etc. So it’s hard to make strong statements about the exact runtime of an algorithm. Instead we use big O notation to express how quickly its runtime grows.

￼

An O(1) function takes constanttime, which is to say that it doesn’t matter how many elements we have, or how huge our input is: it’ll always take the same amount of time and memory to run our algorithm. 

An O(n) function is linear, which means that as our input grows (from ten numbers, to ten thousand, to ten million), the space and time that we need to run that algorithm grows linearly.

For a little contrast, we can also compare these two functions to something starkly different: an O(n²) function, which clearly takes exponentially more time and memory the more elements that you have. It’s pretty safe to say that we want to avoid O(n²) algorithms, just from looking at that crazy red line!

Steps to Rearrange a pointer in a linked list - ORDER IS IMPORTANT
* First, we find the head node of the linked list.
* Next, we’ll make our new node, and set its pointer to the current first node of the list.
* Lastly, we rearrange our head node’s pointer to point at our new node.

The reason order of the steps is important
The reason being that if we point our head node to the new node before connecting the new, still-to-be-inserted, node to the rest of the list that comes afterwards, we’d end up in a cyclical structure, with only two nodes, and we’d effectively lose all of our other data in the list.

Inserting an element at the beginning of a linked list is particularly nice and efficient because it takes the same amount of time, no matter how long our list is, which is to say it has a space time complexity that is constant, or O(1).

￼

But inserting an element at the end of a linked list is a different story. The interesting thing here is that the steps you take to actually do the inserting are the exact same:
* Find the node we want to change the pointer of (in this case, the last node)
* Create the new node we want to insert and set its pointer (in this case, to null)
* Direct the preceding node’s pointer to our new node

However, there’s an added complexity here: we’re not adding something to the beginning of the list, at the head node. Nope — instead, we’re adding something after the last node. So we will need to find the last node. Which means that we’ll need to traverse through the entire linked list to find it. And we know that linked lists are distributed, non-contiguous in memory, which means that each node will live at a totally different “address” in memory! So traversing is going to take time — it’s going to take more time with the more nodes we have.

a linked list is usually efficient when it comes to adding and removing most elements, but can be very slow to search and find a single element.

￼

Additional Resources
* A Beginner’s Guide To Big O Notation, Rob Bell
* Big O Cheat Sheet, Eric Rowell
* Ruby’s Missing Data Structure, Pat Shaughnessy
* When to use a linked list over an array/array list?, StackOverflow
* Data Structures: Arrays vs Linked Lists, mycodeschool
* Static Data Structures vs. Dynamic Data Structures, Ayoma Gayan Wijethunga

SOURCE: https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-05/resources/singly_linked_list.html 




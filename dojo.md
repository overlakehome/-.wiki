[Questions from Cracking the Coding Interview](https://github.com/henry4j/-/blob/master/man/questions.md)

##### 1. Arrays and Strings

1.1 Write a program to determine if a string has all unique characters.  
    What if you cannot use additional data structures? [henry](http://ideone.com/sYfu9m)  
1.2 Write a function, void reverse(char* str), which reverses a null-terminated string. [henry](http://ideone.com/YcU4fh)  
1.3 Write a program to determine if a string is a permutation of the other. [henry](http://ideone.com/F8z77b)  
1.4 Write a method to replace all spaces in a string with %20. [henry](http://ideone.com/7mILyX)  
1.5 Write a method to compress a string using counts of repeated chars, e.g. aabcccccaaa becomes a2b1c5a3.  
1.6 Given an image represented by an NxN matrix, write a method to rotate the image by 90 degrees; in-place, in O(1) space. [henry](http://ideone.com/N48c72)  
1.7 Given an NxN matrix, write a program to set entire row and column to 0 if an element has a value of 0. [henry](http://ideone.com/HX28Ok)  
1.8 Given two strings, write a program to determine if a string is a rotation of the other using isSubstring method. [henry](http://ideone.com/iIhGT4)  

##### 2. Linked Lists

2.1 Write code to remove duplicates from an unsorted linked list. What if you cannot use a temporary buffer? [hylee](http://ideone.com/fMom0l)  
2.2 Implement an algorithm to find the k-th to last element of a singly linked list. [hylee](http://ideone.com/WAiYVn)  
2.3 Given access only to a node, implement an algorithm to delete that node in the middle of a singly linked list. [hylee](http://ideone.com/YDjYUu)  
2.4 Write a program to partition a linked list around a value of x, such that all nodes less than x come before all nodes greater than or equal to x. [hylee](http://ideone.com/F7PWKX)  
2.5 Given two decimal numbers in a linked list where each node contains a single digit, write a program that sums up two numbers. [hylee](http://ideone.com/qqndiw)  
2.6 Given a circular linked list, implement an algorithm which returns the node at the beginning of the loop. e.g., INPUT: a -> b -> c -> d -> e -> c, and OUTPUT: c. [hylee](http://ideone.com/j3nVwv)  
2.7 Implement a method to check if a linked list is a palindrome. [hylee](http://ideone.com/RKU8u3)  

##### 3. Stacks and Queues

3.1 Implement three stacks using a single array.  
3.2 Design a stack that has a min function that returns the minimum element in addition to push and pop. Push, pop, and min should all operate in O(1) time. [hylee](http://ideone.com/VtFtJc)  
3.3 Imagine a literal stack of plates. If the stack gets too high, it might topple. Therefore, in real life, we would likely start a new stack when the previous stack exceeds some threshold. Implement a data structure SetOfStacks that mimics this. SetOfStacks should be composed of several stacks and should create a new stack once the previous one exceeds capacity. SetOfStacks.push() and SetOfStacks.pop() should behave identically to a single stack (that is, pop() should return the same values as it would if there were just a single stack). Implement a function popAt(int index) which performs a pop operation on a specific sub-stack.  
3.4. In the classic problem of the towers of Hanoi, you have 3 towers and N disks of different sizes which can slide onto any tower. The puzzle starts with disks sorted in ascending order of size from top to bottom. i.e., each disk sits on top of an even larger one. You have the following constraints:
(1) only one disk can be moved a a time. (2) a disk is slid off the top of one tower onto the next tower. (3) a disk can only be placed on top of a larger disk. Write a program to move the disks from the first tower to the last using stacks.  
3.5 Implement a queue using two stacks.  
3.6 Write a program to sort a stack in ascending order with biggest items on top. You may use additional stacks to hold items, but you may not copy the elements into any other dsta structure such as an array. The stack supports the following operations: push, pop, peek, and isEmpty.  
3.7 An animal shelter holds only dogs and cats, and operations on a strictly "first in, first out" basis. People must adopt either the oldest (based on the arrival time) of all animals at the shelter, or they can select whether they would prefer a dog or a cat (and will receive the oldest animal of that type). They cannot select which speicific animal they would like. Create the data structures to maintain this system and implement operations such as enqueue, dequeueAny, dequeueDog, and dequeueCat. You may use the LinkedList data structure.  

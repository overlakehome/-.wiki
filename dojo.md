##### [Questions from Cracking the Coding Interview](https://github.com/henry4j/-/blob/master/man/questions.md) - [My Code](http://ideone.com/myrecent)
* [Traverse Bi-tree in Java](http://ideone.com/bn49V7), and [Traverse Bi-tree in Ruby](http://ideone.com/AyUIVP)
* Programming Recipes: [1ruby](http://github.com/overlakehome/-/wiki/1ruby), [1python](http://github.com/overlakehome/-/wiki/pythonista), [proc](https://coderwall.com/p/qfh2ua), [& operator](http://ablogaboutcode.com/2012/01/04/the-ampersand-operator-in-ruby/), [Lambda and & operator](http://www.elonflegenheimer.com/2012/07/08/understanding-ruby-closures.html)

##### 0. Discrete Math 이산 수학
  * a _k_-combination of a set S is a subset of _k_ distinct elements of S, and the # of k-combinations is equals to the binomial coefficient, <b>n! / (k! * (n-k)!)</b>.
  * a _k_-permutation of a set S is an ordered sequence of k distinct elements of S, and the # of _k_-permutation of n objects is denoted variously <sub>n</sub>P<sub>k</sub>, P<sub>n,k</sub>, and P(n,k), and its value is given by <b>n! / (n-k)!</b>.
  * [how many ways are there to merge N companies](http://placementsindia.blogspot.jp/2007/12/solutions-to-few-google-top-interview.html)? `C(n,2)*C(n-1,2)*...*C(2,2) = n!*(n-1)!/(2**(n-1))`

##### 1. Arrays and Strings - [py1](http://nbviewer.ipython.org/github/henry4j/-/blob/master/man/episode1.ipynb), [py2](http://nbviewer.ipython.org/github/henry4j/-/blob/master/man/episode2.ipynb), [CR](http://codereview.stackexchange.com/questions/61107)

1.1 Write a program to determine if a string has all unique characters.
    What if you cannot use additional data structures? [rb](http://ideone.com/sYfu9m)    
1.2 Write a function, void reverse(char* str), which reverses a null-terminated string. [rb](http://ideone.com/YcU4fh)  
1.3 Write a program to determine if a string is a permutation of the other. [rb](http://ideone.com/F8z77b)  
1.4 Write a method to replace all spaces in a string with %20. [rb](http://ideone.com/7mILyX)  
1.5 Write a method to compress a string using counts of repeated chars, e.g., aabcccccaaa becomes a2b1c5a3.  
1.6 Given an image represented by an NxN matrix, write a method to rotate the image by 90 degrees; in-place, in O(1) space. [rb](http://ideone.com/N48c72)  
1.7 Given an NxN matrix, write a program to set entire row and column to 0 if an element has a value of 0. [rb](http://ideone.com/HX28Ok)  
1.8 Given two strings, write a program to determine if a string is a rotation of the other using isSubstring method. [rb](http://ideone.com/iIhGT4)  

##### 2. Linked Lists

2.1 Write code to remove duplicates from an unsorted linked list. What if you cannot use a temporary buffer? [rb](http://ideone.com/fMom0l)  
2.2 Implement an algorithm to find the k-th last element of a singly linked list. [rb](http://ideone.com/WAiYVn)  
2.3 Given access only to a node, implement an algorithm to delete that node in the middle of a singly linked list. [rb](http://ideone.com/YDjYUu)  
2.4 Write a program to partition a linked list around a value of x, such that all nodes less than x come before all nodes greater than or equal to x. [rb](http://ideone.com/F7PWKX)  
2.5 Given two decimal numbers in a linked list where each node contains a single digit, write a program that sums up two numbers. [rb](http://ideone.com/qqndiw)  
2.6 Given a circular linked list, implement an algorithm which returns the node at the beginning of the loop. e.g., INPUT: a -> b -> c -> d -> e -> c, and OUTPUT: c. [rb](http://ideone.com/j3nVwv)  
2.7 Implement a method to check if a linked list is a palindrome. [rb](http://ideone.com/RKU8u3)  

##### 3. Stacks and Queues

3.1 Implement three stacks using a single array.  
3.2 Design a stack that has a min function that returns the minimum element in addition to push and pop. Push, pop, and min should all operate in O(1) time. [rb](http://ideone.com/VtFtJc)  
3.3 Imagine a literal stack of plates. If the stack gets too high, it might topple. Therefore, in real life, we would likely start a new stack when the previous stack exceeds some threshold. Implement a data structure SetOfStacks that mimics this. SetOfStacks should be composed of several stacks and should create a new stack once the previous one exceeds capacity. SetOfStacks.push() and SetOfStacks.pop() should behave identically to a single stack (that is, pop() should return the same values as it would if there were just a single stack). Implement a function popAt(int index) which performs a pop operation on a specific sub-stack.  
3.4 Write a program that solves the tower of Hanoi puzzle of N disks between three rods. [rb](http://ideone.com/DFriin)  
3.5 Implement a queue using two stacks. [rb](http://ideone.com/d7nNM2)  
3.6 Write a program to sort a stack in ascending order with biggest items on top. You may use additional stacks to hold items, but you may not copy the elements into any other data structure such as an array. The stack supports the following operations: push, pop, peek, and isEmpty. [rb](http://ideone.com/nFhk5z)  
3.7 An animal shelter holds only dogs and cats, and operations on a strictly "first in, first out" basis. People must adopt either the oldest (based on the arrival time) of all animals at the shelter, or they can select whether they would prefer a dog or a cat (and will receive the oldest animal of that type). They cannot select which speicific animal they would like. Create the data structures to maintain this system and implement operations such as enqueue, dequeueAny, dequeueDog, and dequeueCat. You may use the LinkedList data structure. [rb](http://ideone.com/rK7jDy)  

##### 4. Trees and Graphs

4.1 Implement a function to check if a binary tree is balanced. For the purposes of this question, a balanced tree is defined to be a tree such that the heights of two subtrees of any node never differ by more than one. [rb](http://ideone.com/4u6KQG)  
4.2 Given a directed graph, design an algorithm to find out whether there is a route between two nodes. [rb](http://ideone.com/ZCnEYV)  
4.3 Given a sorted (increasing order) array, implement an algorithm to create a binary search tree with minimal height. [rb](http://ideone.com/4u6KQG)  
4.4 Given a binary tree, design an algorithm which creates a linked list of all the nodes at each depth, e.g., if you have a tree with depth D, you will have D linked lists.  
4.5 Implement a function to check if a binary tree is a binary search tree. [rb](http://ideone.com/4u6KQG)  
4.6 Design an algorithm to find the next node (i.e., in-order successor) of a given node in a binary search tree. You may assume that each node has a link to its parents. [rb](http://ideone.com/cwCNaF)  
4.7 Design an algorithm to find the first common ancestor of the nodes in a binary tree. Avoid storing additional nodes in a data structure. Note: this is not necessarily a binary search tree. [rb](http://ideone.com/MBrgSv)  
4.8 You have two very large binary trees: T1 with millions of nodes, and T2 with hundreds of nodes. Design an algorithm to decide if T2 is a subtree of T1. A tree T2 is a subtree of T1 if there exists a node in T1 such that the subtree of n is identical to T2. i.e., if you cut off the tree at node n, the two trees would be identical. [rb](http://ideone.com/vK7T6a)  
4.9 Given a binary tree in which each node contains a value. Design an algorithm to print all paths which sum to a given value. Note that a path can start or end anywhere in the tree. [rb](http://ideone.com/tHrNC0)  

##### 5. Bit Operations

5.1 You are given two 32-bit numbers, N and M, and two bit positions, i and j. Write a method to insert M into N such that M starts at bit j and ends at bit i. You can assume that the bits j through i have enough space to fit all of M. That is, if M = 10011, you can assume that there are at least 5 bits between j and i. You would not, for example, have j = 3 and i = 3, because M couldn't be fully fit beween bit 3 and bit 2. e.g., INPUT: n = 10000000000, m = 10011, i = 2, j = 6, and OUTPUT: n = 10001001100.  
5.2 Given a real number between 0 and 1 (e.g. 0.72) that is passed in as a double print the binary representation. If the number cannot be represented accurately in binary with at most 32 characters, print "ERROR".  
5.3 Given a positive integer, print the next smallest and the next largest number that have the same number of 1 bits in their binary representation.  
5.4 Explain what the following program does: ((n & (n - 1)) == 0).  
5.5 Write a method to compute the number of bits to convert integer A to integer B, e.g., INPUT: 31, 14, OUTPUT: 2.  
5.6 Write a program to swap odd and even bits in an integer with as few instructions as possible -- bit 0 and bit 1 are swapped, bit 2 and bit 3 are swapped, and so on.  
5.7 An array A contains all the integers from 0 to n, except for one number which is missing. In this problem, we cannot access an entire integer in A with a single operation. The elements of A are represented in binary, and the only operation we can use to access them is "fetch the jth bit of A[i]" which takes constant time. Write a program that finds a missing number in O(n) time.  
5.8 A monochrome screen is stored as a single array of bytes allowing eight consecutive pixels to be stored in one byte. The screen has width w, where w is divisible by 8 (this is no byte will be split across rows). The height of the screen of course can be derived from the length of the array and the width. Implement a function drawHorizontalLine(byte[] screen, int width, int x1, int x2, int y) which draws a horizonal line from (x1, y) to (x2, y).  

##### 6. Brain Teasers

6.1 You have 20 bottles of pills. 19 bottles have 1-gram pills, but one has pills of 1.1 grams. Given a scale that provides an exact measurement, how would you find the heavy bottle? You can only use the scale once.  
6.2 There is an 8x8 chessboard in which two diagonally opposite corners have been cut. Is it possible to cover the entire board using 31 dominos where a single domino can cover exactly two squares?  
6.3 You have a five-quart jug, a three-quart jug, and an unlimited supply of water (but no measuring cups). How would you come up with exactly four quarts of water?  
6.4 All blue-eyed people on an island must leave the island ASAP. There will be a flight out at every 8:00 pm. Each person can see everyone else's eye color, but they do not know his or her own. Additionally, they do not know how many people have blue eyes, although they do know that at least one person does. How many days will it take the blue-eyed people to leave?  
6.5 There is a building of 100 floors. If an egg drops from the n-th floor or above, it will break. You're given two eggs. Find N, while minimizing the number of drops for the worse case.  
6.6 There are 100 closed lockers in a hallway. A man begins by opening all 100 lockers. Next, he closes every second locker. Then, on his third pass, he toggles every third locker. This process continues for 100 passes, such that on each pass i, the man toggles every i-th locker. How many lockers will be open?  

##### 7. Math and Probability

7.1 You have a basketball hoop and someone says that you can ply one of two games. Game 1: You get one shot to make the hoop. Game 2: You get three shoots and you have to make two of three shots. If p is the probability of making a particular shot, for which values of p should you pick one game or the other? `p > ` 3*p<sup>2</sup>(1-p).  
7.2 There are three ants on different vertices of a triangle. What is the probability of collision (between any two or all of them) if they start walking on the sides of the triangle? Assume that each ant randomly picks a direction, which either direction being equally like to be chosen, and that they walk at the same speed. Similarly, find the probability of collision with n ants on an n-vertex polygon. p(collision) = 1-p(no-collision) = 1-2/8.  
7.3 Given two lines on a Cartesian plane, determine whether the two lines would intersect.  
7.4 Write methods to implement the multiply, subtract, and divide operations for integer. Use only the add operator.  
7.5 Given two squares on a 2D plane, find a line that would cut these two squares in half. Assume that the top and bottom sides of the square run parallel to the x-axis.  
7.6 Given a 2D graph with points on it, find a line, which passes the most number of points.  
7.7 Deign an algorithm to find the k-th number such that the only prime factors are 3, 5, and 7.  

##### 8. Object-Oriented Design

8.1 Design a data structure for a generic deck of cards. How would you subclass the data structure to implement blackjack.  
8.2 Imagine a call center with three levels of employees: respondent, manager, and director. An incoming call must be first assigned to a respondent who is free. If the respondent can't handle the call, he or she must escalate the call to a manager. If the manager is not free or not able to handle it, then the call should be escalated to a director. Design the data structures for this problem, and implement a method dispatchCall() which assigns a call to the first available employee.  
8.3 Design a musical jukebox using OO principles.  
8.4 Design a parking lot using OO principles.  
8.5 Design data structures for an online book reader system.  
8.6 Design data structures and an algorithm for a jigsaw puzzle. You can assume that you have a fitsWith method which when passed two puzzle pieces return true if the two pieces belong together.  
8.7 Design a chat server. In particular, provide details about the various backend components, classes, and methods. What would be the hardest problems to solve?  
8.8 Othello is played as follows. Each Othello piece is white on one side and black on the other. When a piece is surrounded by its opponents on both the left and right sides, or both the top and bottom, it is said to be captured and its color is flipped. On your turn, you must capture at least one of your opponent's pieces. The game ends when either user has no more valid moves. The win is assigned to the person with the most pieces. Implement the OOD for Othello.  
8.9 Design the data structures and algorithms for in-memory file system. Illustrate with an example in code where possible.  
8.10 Design and implement a hash table, which uses chaining (linked lists) to handle collisions.  

##### 9. Recursion and DP

9.1 Given a staircase with n steps, write a program to count the number of possible ways to climb it, when one can hop either 1, 2, or 3 steps at a time.  
9.2 Given NxM grid, write a program to route a robot from (0, 0) to (N, M). How many possible ways are there, when the robot can move in two directions: right, and down. What if there are some spots of off-limits?  
9.3 Given an array of sorted integers, write a method to find a magic index where A[i] = i. What if integers are not distinct?  
9.4 Write a method to generate all subsets of a set.  
9.5 Write a method to generate all permutations of a string.  
9.6 Write a program to generate all possible, valid combinations of n-pairs of parenthesis, e.g., INPUT: 3, OUTPUT: ((())), (()()), (())(), ()(()), ()()().  
9.7 Write a flood-fill method to fill in a new color until the color changes from the original color; given a point and a new color.  
9.8 Given infinite # of coins (25, 10, 5, and 1 cents), write a method to count the number of ways to represent n cents.  
9.9 Given an NxN chessboard, write a program to place eight queens so that none of them share the same row, column, or diagonal.  
9.10 Given n boxes that cannot be rotated, but can only be stacked up, write a method to find the tallest possible stack, where the height of a stack is the sum of height of each box.  
9.11 Given a boolean equation, write a program to count the number of ways to parenthesize the expression such that equation is true, e.g., INPUT: Expression: 1^0|0|1, Desired Result: false(0), OUTPUT: 2 ways: 1^((0|0)|1) and 1^(0|(0|1)).  

##### 10. Scalability and System Design

10.1 Build a web service that will be called by up to 1000 client apps to get stock price histories (open, close, high, low). How would you develop, deploy, monitor, and troubleshoot it?  
10.2 How would you design the data structures for a large social network like Facebook or LinkedIn? How would you design an algorithm to show connections, or paths, e.g., Me -> Bob -> Susan -> Jason.  
10.3 Given a file of 4B non-negative integers, find missing numbers using 1GB RAM? What if given 10MB RAM over 1B unique integers? byte counters (**16M + 32B**) vs. word counters (**131_076B + 8KB**)
* counters: `16_843_010B` (x up to 255) vs. `65_538W` (x up to 65_535).
* bit sets: `255 bits` (=32B) vs. `65_535 bits` (=8KB).

10.4 Given an array of numbers from 1 to N (at most 32,000), find duplicate entries usign 4KB RAM.  
10.5 Designing a web crawler, how would you avoid getting into infinite loops? URLs in hashset? Come up with a signature of page based on snippets of the content.  
10.6 Given 10B URLs, how would you find duplicates? may store them into "#{h}.txt" where h = hash(url) % 4000.  
10.7 Design a web site for a search engine out of 100 machines that respond to search queries. Design a cache system for most recent queries; process updates, when data changes.  

##### 11. Sorting and Searching

11.1 Given two sorted arrays, A and B, where A has a large enough buffer at the end to hold B, write a method to merge B into A.  
11.2 Write a method to sort an array of string such that all anagrams are next to each other.  

```java
Function<String, String> anagram = s -> s.chars().sorted().collect(StringBuilder::new, StringBuilder::appendCodePoint, null).toString();
Comparator<String> compareByLength = (Comparator<String>)((a, b) -> a.length() - b.length());
Comparator<String> compareByAnagram = compareByLength.thenComparing((a, b) -> anagram.apply(a).compareTo(anagram.apply(b)))
anagrams = anagrams.stream().sorted().collect(Collectors.toList());
```

11.3 Given an array of sorted integers that has been rotated a number of times, write code to find an element in the array.  
11.4 Given a 20 GB file with a string per line, how would you sort the file.  
11.5 Given an array of sorted strings, which is interspersed with empty strings, write a method to find the location of a given string, e.g., find 'ball' in **['at', '', 'ball', '', '', 'car', '', 'dad', '', '']**.  
11.6 Given an NxM matrix in which each row and each column is sorted in ascending order, write a method to find an element.  
11.7 Write a program to design a circus of the largest tower of people standing atop one another's shoulders. For practical and aesthetic reasons, each person must be both shorter and lighter than the person below him or her.  
11.8 Design and implement a data structure and an algorithm that can track a stream of numbers, and tell the rank of a value x (the number of values less than or equal to x).  

##### 12. Testing

12.1 Find a mistake in the following program: 
```c 
unsigned int i;
for (i = 100; i >= 0: --i)  
    printf("%d\n", i);
```

12.2 Given an app that crashes occasionally (1 out of 100 times), how would you get to the root cause? How would you test it? uses single-threaded CRT library.  
12.3 Given a method boolean canMoveTo(int x, int y), which is part of the Piece class, and tells if one can place a piece at position(x, y), how would you test it?  
12.4 How would you load test a web page without using any test tools?  
12.5 How would you test a pen?  
12.6 How would you test an ATM in a distributed banking system?  

##### 14. Java

14.1 In terms of inheritance, what is the effect of keeping a constructor private?  
14.2 In Java, does the finally block get executed if we insert a return statement inside the try block of a try-catch-finally?  
14.3 What is the difference between final, finally, and finalize?  
14.4 What is the difference between templates in C++ and generics in Java.  
14.5 What is reflection is in Java? How useful is it?  
14.6 Implement a CircularArray class that supports an array-like data structure, which can be effectively rotated. The class should use a generic type, and should support iteration via the standard for (Object o : circularArray) notation.  

##### 16. Threads & Locks

16.1 What's the difference between a thread and a process?  
16.2 How would you measure the time spent in a context switch?  
16.3 Implement a dining philosopher method that avoids deadlocks over the chopsticks at a round table.  
16.4 Design a class which provides a lock only if there are no possible deadlocks.  
16.5 Given an instance of class Foo, three different threads can execute first, second, and third methods in order.
```java
public class Foo {
    public void first() { ... }
    public void second() { ... }
    public void third() { ... }
}
```

16.6 Given an instance of a class with a synchronized method A and a normal method B, can two threads can execute A at the same time? Can two threads execute A and B at the same time?  

##### 17. Moderate Problems

17.1 Write a method to swap two numbers in place without using temporary variables.  
17.2 Write a program to determine if someone has won a game of tic-tac-toe.  
17.3 Write a method to compute the number of trailing zeros in n factorial.  
17.4 Write a method to find the maximum of two numbers.  
17.5 The Game of Master Mind is played as follows:  
The computer has four slots, and each slot will contain a ball that is red (R), yellow (Y), green (G), or blue (B). For example, the computer might have RGGB (Slot #1 is red, Slot #2 and #3 are green, Slot #4 is blue).
When you guess the correct color for the correct slot, you get a "hit". If you guess a color that exists but in the wrong slot, you get a "pseudo-hit". Note that a slot that is a hit can never count as a pseudo-hit. e.g.
If the actual solution is RGBY and you guess GGRR, you have one hit and one pseudo-hit. Write a method that given a guess and a solution, return the number of hits and pseudo-hits.  
17.6 Given an array of integers, write a method to find indices m and n such that if you sorted elements m through n, the entire array would be sorted. Minimize n - m (that is, find the smallest such sequence). e.g.  
INPUT: 1, 2, 4, 7, 10, 11, 7, 12, 6, 7, 16, 18, 19  
OUTPUT: 3, 9  
17.7 Given any integer, print an English phrase that describes the integer (e.g. "One Thousand. Two Hundred Thirty Four").  
17.8 Given an array of integers (both positive and negative), write a program to find the max sum sub-array (contiguous sequence).  
17.9 Design a method to find the frequency of occurrences of any given word in a book.  
17.11 Given a method rand5() that generates a random number between 1 and 5 (inclusive), write a method that generates a random number between 1 and 7 (inclusive).  
17.12 Write a program to find all pairs of integers within an array which sum to a certain value.  
17.13 Write a method to convert a binary tree to a doubly linked list. Keep the values in order while converting in-place.  
17.14 Oh, no! You have accidently removed all spaces, punctuation, and capitalization a document. A sentence like "I reset the computer. It still didn't boot!" would become "iresetthecomputeritstillldidntboot". You figure that you can add back in the punctuation and capitalization later, once you get the individual words properly separated. Most of the words will be in a dictionary, but some strings, like proper names, will not.  
Given a dictionary (a list of words) design an algorithm to find the optimal way of un-concatenating a sequence of words. In this case, "optimal" is defined to be the parsing which minimizes the number of unrecognized sequences of characters, e.g., the string "jesslookedjustliketimherbrother" would be optimally parsed as "JESS looked just like TIM her brother". This parsing has seven unrecognized characters, which we have capitalized for clarity.  

##### 18. Hard Problems

18.1 Write a method that adds two numbers. You should not use the addition (+) arithmetic operator.  
18.2 Write a method to shuffle a deck of cards. Each of the 52! permutations of the deck has to be equally probable.  
18.3 Write a method to randomly sample m integers out of n integers. Each element must have equal probability of being chosen.  
18.4 Write a function to count the number of 2s that appear in all the numbers between 0 and n (inclusive), e.g., input: 25, output: 9 (2, 12, 20, 21, 22, 23, 24, and 25); note that 22 counts for two 2s.  
18.5 Given a large text file containing words, find the shortest distance between two or k words in terms of the number of words. What is the time and space complexity?  
18.6 Write a program to find the smallest one million numbers in one billion numbers. Assume that the computer memory can hold all one billion numbers.  
18.7 Given a list of words, write a program that returns the longest word made of other words, e.g., return "doityourself" given a list, "doityourself", "do", "it", "yourself", "motherinlaw", "mother", "in", "law".  
18.8 Given a string s and an array of smaller strings Q, write a program to search s for each small string in Q.  
18.9 Write a program that can quickly answer a median value, while random numbers are being generated and offered (a median bag).  
18.10 Given two words of equal length that are in a dictionary, write a method to transform one word into another word by changing only one letter at a time. The new word you get in each step must be in the dictionary.  
18.11 Given a square matrix of black and white cells, write a program to find the maximum sub-square such that all four borders are filled with black pixels.  
18.12 Given a square matrix of positive and negatives integers, write a program to find the sub-matrix with the largest possible sum.  
18.13 Given millions of words, write a program to create the largest possible rectangle of letters such that every row forms a word (reading left to right) and every column forms a word (reading top to bottom).  
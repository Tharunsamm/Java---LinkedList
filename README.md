# Java LinkedList Practice

## Overview

This project contains Java practice programs focused on **LinkedList** and its commonly used operations.

The exercises demonstrate how to create and manipulate LinkedLists using the Java Collections Framework, including inserting, removing, retrieving, searching, iterating, cloning, comparing, and rearranging elements.

## Programs Covered

1. Append an element to the end of a LinkedList
2. Iterate through all elements
3. Iterate from a specified position
4. Iterate through a LinkedList in reverse order
5. Insert an element at a specified position
6. Insert elements at the first and last positions
7. Insert an element at the front
8. Insert an element at the end
9. Insert multiple elements at a specified position
10. Find the first and last occurrence of an element
11. Display elements and their positions
12. Remove a specified element
13. Remove the first and last elements
14. Remove all elements
15. Swap two elements
16. Shuffle LinkedList elements
17. Join two LinkedLists
18. Clone a LinkedList
19. Remove and return the first element
20. Retrieve the first element without removing it
21. Retrieve the last element without removing it
22. Check whether a particular element exists
23. Convert a LinkedList to an ArrayList
24. Compare two LinkedLists
25. Check whether a LinkedList is empty
26. Replace an element in a LinkedList

## Technologies Used

* Java
* Java Collections Framework
* LinkedList
* ArrayList
* Collections Class
* VS Code
* Git
* GitHub

## Important Methods Practiced

```java
add()
addFirst()
addLast()
addAll()
get()
getFirst()
getLast()
set()
remove()
removeFirst()
removeLast()
contains()
indexOf()
lastIndexOf()
clear()
size()
isEmpty()
clone()
```

Methods from the `Collections` utility class:

```java
Collections.swap()
Collections.shuffle()
```

## Example

```java
import java.util.LinkedList;

public class Example {
    public static void main(String[] args) {

        LinkedList<String> colors = new LinkedList<String>();

        colors.add("Red");
        colors.add("Blue");
        colors.add("Green");

        colors.addFirst("Yellow");
        colors.addLast("Black");

        System.out.println(colors);
    }
}
```

### Output

```text
[Yellow, Red, Blue, Green, Black]
```

## How to Run

Compile the Java program:

```bash
javac q1.java
```

Run the program:

```bash
java q1
```

## Learning Objectives

Through these exercises, I practiced:

* Creating and initializing a LinkedList
* Adding elements to a LinkedList
* Using `addFirst()` and `addLast()`
* Removing first and last elements
* Accessing elements
* Iterating forward and backward
* Searching for elements
* Replacing elements
* Swapping and shuffling elements
* Joining multiple LinkedLists
* Cloning LinkedLists
* Converting a LinkedList to an ArrayList
* Checking whether a LinkedList is empty
* Understanding common LinkedList operations

## Author

**Tharun Sammeta**

Java Collections Framework Practice

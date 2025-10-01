# Experiment 11 - Classes and Objects

---

## Aim
- To study and implement **classes and objects** in C++, the foundation of Object-Oriented Programming (OOP).
- To understand the difference between defining member functions **inside and outside** a class definition.
- To explore the role of **public and private access specifiers** in achieving encapsulation.

---

## Tools Used
- Visual Studio Code
- MinGW-w64 with g++ Compiler

---

## Theory
In C++, **classes and objects** are the core concepts of OOP. A **class** is a user-defined blueprint that bundles data members (variables) and member functions (methods) together. An **object** is an instance of a class, which holds the actual data.

### The Class
A class defines the structure and behavior of its objects. Key features include:
- **Data Members:** Variables that hold the state of an object.
- **Member Functions:** Functions that operate on the data members.
- **Access Specifiers:**
    - `public`: Members are accessible from outside the class.
    - `private`: Members are accessible only by member functions of the same class (this is the principle of data hiding or encapsulation).

### The Object
An object is a real-world entity created from a class.
- When an object is created, memory is allocated for its data members.
- Each object has its own copy of the class's data members.
- Example: `Student s1;` creates an object `s1` of the class `Student`.

### Function Definitions
- **Inside the Class:** The function's body is written directly within the class declaration. This is suitable for small, simple functions.
- **Outside the Class:** The function is declared inside the class, but its body is defined outside using the scope resolution operator (`::`). This is preferred for larger functions to keep the class definition clean.

---

## Algorithm / Logic

### Program 1: Cube Volume (Functions Defined Outside Class)
1.  **Start**
2.  Define a class `Cube` with a private member `side` and a public member function `getSide()`.
3.  Declare another public function `calculateVolume()` inside the class.
4.  Outside the class, define `calculateVolume()` using `Cube::calculateVolume()`. This function calculates `side * side * side`.
5.  In `main()`, create an object `c1` of the `Cube` class.
6.  Call `c1.getSide()` to take user input for the side.
7.  Call `c1.calculateVolume()` to compute and display the result.
8.  **End**

### Program 2: Cuboid Volume (Functions Defined Inside Class)
1.  **Start**
2.  Define a class `Cuboid` with private members `length`, `breadth`, `height`.
3.  Define a public member function `input()` inside the class to take user input for the dimensions.
4.  Define another public member function `displayVolume()` that calculates and prints `length * breadth * height`.
5.  In `main()`, create an object `v1`, call `v1.input()`, and then `v1.displayVolume()`.
6.  **End**

### Program 3: Reverse an Array using a Class
1.  **Start**
2.  Define a class `ArrayOps` with a public member function `reverseArray(int arr[], int size)`.
3.  The `reverseArray` function uses a `for` loop that iterates from `i = size - 1` down to `0` and prints each element `arr[i]`.
4.  In `main()`, declare an integer array and initialize it.
5.  Create an object `obj` of the `ArrayOps` class.
6.  Call `obj.reverseArray()` with the array and its size as arguments.
7.  **End**

---

## Conclusion
This experiment demonstrates the foundational importance of classes and objects in C++. A class acts as a blueprint defining structure and behavior, while an object is a real entity that works with data. Using access specifiers like `public` and `private` allows for encapsulation, protecting data from unintended access. Defining methods inside the class is convenient for simplicity, whereas defining them outside improves code organization and readability. These OOP principles are essential for modeling real-world problems and building reusable, modular software.

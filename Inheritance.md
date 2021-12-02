Inheritance is defined as the capability of a class to derive properties and characteristics from another class. There are multiple different types of inheritance including multiple inheritance, hierarchical inheritance, single inheritance, and multilevel inheritance.

Single Inheritance: 
![](https://media.geeksforgeeks.org/wp-content/uploads/single-inheritance.png)

```cpp
class A{

};

class B: public A{

};
```
Multiple Inheritance: 
![](https://media.geeksforgeeks.org/wp-content/uploads/multiple-inheritance.png)
```cpp
class A{

};

class B{

};

class C: public A, public B{

};

```

Hierarchial Inheritance:
![](https://media.geeksforgeeks.org/wp-content/uploads/hierarchical-inheritance.png)
```cpp
class A{

};

class B: public A{

};

class C: public A{

};

```

Multi-Level Inheritance: 
![](https://media.geeksforgeeks.org/wp-content/uploads/multilevel-inheritance.png)

```cpp
class A{

};

class B: public A{

};

class C: public B{

};
```

Source: https://www.geeksforgeeks.org/inheritance-in-c/
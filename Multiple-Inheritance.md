Multiple Inheritance is a special type of inheritance where one class is comprised of two or more parent classes. The constructors of inherited classes are called in the same order in which they are inherited. 

```cpp
class A
{
public:
  A()  { cout << "A's constructor called" << endl; }
};
  
class B
{
public:
  B()  { cout << "B's constructor called" << endl; }
};
  
class C: public B, public A  // Note the order
{
public:
  C()  { cout << "C's constructor called" << endl; }
};
```
In this example, the constructors will be called in the order of B, then A, then finally C.

Source: https://www.geeksforgeeks.org/multiple-inheritance-in-c/
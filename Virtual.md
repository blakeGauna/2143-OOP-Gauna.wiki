A virtual function is a member function that is declared within a base class and is overridden by a derived class. Pretty much, if you use the virtual keyword, you're saying that you're going to define a method but implement it later in a child class.

```cpp
class base {
public:
    virtual void print()
    {
        cout << "print base class" << endl;
    }
 
    void show()
    {
        cout << "show base class" << endl;
    }
};
 
class derived : public base {
public:
    void print()
    {
        cout << "print derived class" << endl;
    }
 
    void show()
    {
        cout << "show derived class" << endl;
    }
};
 
int main()
{
    base* bptr;
    derived d;
    bptr = &d;
 
    // virtual function, binded at runtime
    bptr->print();
 
    // Non-virtual function, binded at compile time
    bptr->show();
}
```
The output for this code is 

print derived class


show base class


The reason for this is because virtual is used in the base class for only the print method and not the show method. The virtual states that the method will be overridden.

Source: https://www.geeksforgeeks.org/virtual-function-cpp/
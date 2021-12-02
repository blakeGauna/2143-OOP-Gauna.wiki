C++ polymorphism means that a call to a member function will cause a different function to be executed depending on the type of object that invokes the function. 

```cpp
class Shape {
   protected:
      int width, height;
      
   public:
      Shape( int a = 0, int b = 0){
         width = a;
         height = b;
      }
      int area() {
         cout << "Parent class area :" <<endl;
         return 0;
      }
};
class Rectangle: public Shape {
   public:
      Rectangle( int a = 0, int b = 0):Shape(a, b) { }
      
      int area () { 
         cout << "Rectangle class area :" <<endl;
         return (width * height); 
      }
};

class Triangle: public Shape {
   public:
      Triangle( int a = 0, int b = 0):Shape(a, b) { }
      
      int area () { 
         cout << "Triangle class area :" <<endl;
         return (width * height / 2); 
      }
};

// Main function for the program
int main() {
   Shape *shape;
   Rectangle rec(10,7);
   Triangle  tri(10,5);

   // store the address of Rectangle
   shape = &rec;
   
   // call rectangle area.
   shape->area();

   // store the address of Triangle
   shape = &tri;
   
   // call triangle area.
   shape->area();
   
   return 0;
}
```
When this is ran, the output is 

Parent Class Area:

Parent Class Area:

The way to fix it is to use the virtual keyword in our parent class, which means we're gonna define our area function later in the child classes.
```cpp
class Shape {
   protected:
      int width, height;
      
   public:
      Shape( int a = 0, int b = 0) {
         width = a;
         height = b;
      }
      **virtual** int area() {
         cout << "Parent class area :" <<endl;
         return 0;
      }
};
```
The output is now 

Rectangle class area

Triangle class area



Polymorphism at its finest

Source: https://www.tutorialspoint.com/cplusplus/cpp_polymorphism.htm

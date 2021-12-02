Two or more functions can have the same name but different parameters, such functions are called function overloading. This is useful when you want more than one constructor so you can pass your parameters through instead of the normally generated ones.

```cpp
class a{

 int c;

   a(){
     c = 42;
   }
   
   a(int a){
     c = a;
   }

};
```
In this example, in these constructors, you can by default make c = 42, or you can make c equal whatever number you want by passing in a parameter.

Source: https://www.mygreatlearning.com/blog/function-overloading-in-cpp/#:~:text=Definition%3A%20Two%20or%20more%20functions,various%20types%20of%20argument%20lists.
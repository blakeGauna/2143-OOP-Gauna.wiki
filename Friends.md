A friend function is a function that is declared outside a class but is capable of accessing the private and protected members of the class. For example, if we want two classes to share their members, we make them friends using the friend keyword. 

```cpp
class class_name
{
      friend class friend_class;// declaring friend class
};
class friend_class
{
};
```

Source: https://www.mygreatlearning.com/blog/friend-functions-in-cpp/ 
The instance variables are also known as objects. The instance variables are used to access the class members from outside the class. 

```cpp
class Sample{
    public:
        int a, b;
        void setData(){
            cout << "Enter a and b values: ";
            cin >> a >> b;
        }
        void getData(){
            cout << "a = " << a << endl << "b = " << b << endl;
        }
};

int main()
{
    Sample s;

    s.setData();
    s.getData();

    return 0;
}
```

In this example, "s" is the instance variable being created of type Sample, which is just a user-defined data type, or class.


Source: http://btechsmartclass.com/c_plus_plus/theory_tutorials/cplusplus_variables.html
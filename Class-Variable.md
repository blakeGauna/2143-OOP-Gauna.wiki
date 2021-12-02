Any variable declared with the static modifier of which only one copy exists no matter how many instances of the class exist.

```cpp
struct Request {

    static int count;
    int number;

    Requestobject() {
        number = count; // modifies the instance variable "this->number"
        ++count; // modifies the class variable "Request::count"
    }

};

int Request::count = 0;
```
In this coding example, every time you call the constructor, the static keyword "count" will be incremented how many times you do so.



Source: https://en.wikipedia.org/wiki/Class_variable
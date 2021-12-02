When a variable is declared as static, space for it gets allocated for the lifetime of the program. Even if the function is called multiple times, space for the static variable is allocated only once and the value of the variable in the previous call gets carried through the next function call. This can be useful if you want to keep track of a certain number of iterations throughout your program.

![](https://www.journaldev.com/wp-content/uploads/2013/02/java-static-keyword.png)

Source: https://www.geeksforgeeks.org/static-keyword-cpp/
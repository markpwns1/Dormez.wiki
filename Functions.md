Here is where Dormez strays from other languages somewhat. You cannot simply declare a function, but instead must assign a function to a variable. It's way more simple than it sounds. Here's an example:

    declare function exampleFunction {
        console.print("Hello world");
    }
    
Then you can call the function like in other languages.

    exampleFunction();
    
This will print 'Hello world'.
Functions can also take parameters:

    declare function addAndPrint : x, y {
        console.print(x + y);
    }
    
And finally, functions can also return values:

    declare function add : x, y {
        return x + y;
    }
    
You can also use return for flow control reasons:

    declare function func : x {
        if x > 0 {
            return;
        }
        
        // ...
    }
    
When a value is not returned, a function will return `void`, which is technically a primitive type, like C#'s `null`.

### Function Scoping Rules
Function scoping in Dormez is quite different than in most languages. The important part is that a function **is not** outside the scope that called it. Refer to the following example:
    
    declare foo = function {
        return x + y;
    }
    
    declare bar = function {
        declare x = 5;
        declare y = 10;
        console.print(foo());
    }
    
    bar();
    
This will print 15. This is because `x` and `y` are still in scope. But why are they still in scope? That's because in Dormez, all functions are basically treated as though they were just code appended where they are called. The code above can pretty much be considered to be the code below:

    declare bar = function {
        declare x = 5;
        declare y = 10;
        console.print(function { return x + y; }());
    }
    
    bar();
    
Of course, that's not actually how the Dormez interpreter handles functions internally, so rest assured that calling a function is efficient and comes with minimal overhead.

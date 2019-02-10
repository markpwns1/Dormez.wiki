# Variables

Variables in Dormez are declared using the `declare` keyword.

    declare x = 5;
    declare y;

If a variable is not assigned a value when it is declared, its value will be `undefined`.

Variables obey scoping rules identical to most other languages.

    // prints 5
    declare x = 5;
    {
        console.print(x); 
    }

    // Throws an error
    {
        declare y = 5;
    }
    console.print(y);

Function and templates may be defined.

    dec
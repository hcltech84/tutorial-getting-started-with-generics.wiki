In this section, you'll add a single generic function that can receive a map containing either integer or float value, effectively replacing the two functions you just created with a single function.

To support value of either type, the single function will need a way to declare what types it supports. The calling code, on the other hand, will need a way to specify whether it's calling with an integer or float.

To support this, you'll write a function that declares **type parameters** in addition to its ordinary function parameters. These type parameters make the function **generic**, enabling it to work with arguments of different types. You'll call the function with type arguments and ordinary function arguments.

Each type parameter has a type constrain
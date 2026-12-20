# 3. Module Functions
A module is a file containing useful functions and other Python code.
Python's math module provides mathematical functions.

Importing an entire module



    import math

    print(math.sqrt(16))            # 4.0
    print(math.log2(64))            # 6.0


When the complete module is imported, use the module name before its
function:

    math.sqrt(16)


Importing selected functions
    from math import sqrt, log2


    print(sqrt(16))         # 4.0
    print(log2(64))         # 6.0


Here, the functions can be used directly because they were imported by name.

Viewing the contents of a module
dir()   displays the names available inside a module:

    import math


    print(dir(math))


Other useful functions and values in the math module include:

    import math

    print(math.ceil(4.2))            # 5
    print(math.floor(4.8))           # 4
    print(math.pow(2, 3))            # 8.0
    print(math.pi)                   # 3.141592...


math.pi   is a value provided by the module, so it is used without parentheses.

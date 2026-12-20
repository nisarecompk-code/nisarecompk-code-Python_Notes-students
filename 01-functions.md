# 1. Functions
A function is a reusable block of code that performs a task.
Without a function, the GST calculation must be repeated:

    price = 100
    new_price = price + 0.18 * price


    print(new_price)


A function is created using the def keyword:

    def add_gst(price):
         new_price = price + 0.18 * price
         print(new_price)


Call the function whenever the calculation is needed:

    add_gst(100)      # 118.0
    add_gst(200)      # 236.0


Python function names normally use lowercase letters and underscores, such
as add_gst .

Parameters and arguments
A parameter is a variable written in the function definition:

    def add_gst(price):
        print(price + 0.18 * price)


An argument is the actual value passed while calling the function:

    add_gst(100)


Here, price is the parameter and 100 is the argument.

Multiple parameters




    def add_numbers(num1, num2):
        print(num1 + num2)


    add_numbers(10, 20)


Output:





Returning a value
return   sends a result back to the place where the function was called.

    def add_gst(price):
        new_price = price + 0.18 * price
           return new_price


    final_price = add_gst(100)


    print("Final price:", final_price)


A returned value can be stored or used in another calculation:

    price1 = add_gst(100)
    price2 = add_gst(200)


    total = price1 + price2
    print("Total:", total)


Function with no parameters
    def greet():
        print("Welcome to Python!")

    greet()

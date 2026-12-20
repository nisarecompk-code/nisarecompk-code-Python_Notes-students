# 1. Type Conversion / Casting
Type conversion changes a value from one data type to another.

    age = input("What's your age? ")


    print(age)
    print(type(age))


input()   returns a string, so this produces an error:

    # print(age + 1)


Convert it into an integer before performing a calculation:

    age = int(input("What's your age? "))


    print(age + 1)


Common conversion functions:

    number = 20


    print(float(number))           # 20.0
    print(str(number))             # "20"
    print(bool(number))            # True


The value must be suitable for conversion:




    age = int("18")              # Valid
    price = float("9.5")         # Valid

    # int("hello")               # Error

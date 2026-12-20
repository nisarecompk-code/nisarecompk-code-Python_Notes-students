# 4. Keywords
Keywords are reserved words with predefined meanings in Python.
Examples include:

   if, else, for, while, in, True, False, and, or, not




Keywords cannot be used as variable names:

    # for = 10      # Invalid


The in keyword
Use in to check whether text is present inside a string:

    name = "Tony Stark"


    print("S" in name)             # True
    print("s" in name)             # False
    print("ark" in name)           # True


The result is either True or False , and the check is case-sensitive.
Use find() when you need the position:





    print(name.find("Stark"))        # 5


Use in when you only need to check whether it exists:

    print("Stark" in name)       # True

# 3. String Methods
    name = "Tony Stark"


upper() and lower()

    print(name.upper())          # TONY STARK
    print(name.lower())          # tony stark





These methods return new strings. They do not change the original:

    print(name.upper())
    print(name)        # Tony Stark


Python strings are immutable, which means they cannot be changed directly.
To save the new value:

    name = name.upper()


    print(name)


find()
find()   returns the position where a character or piece of text begins:

    name = "Tony Stark"


    print(name.find("ark"))           # 7
    print(name.find("T"))             # 0
    print(name.find("X"))             # -1


Python starts counting positions from 0 . A result of -1 means the text was not
found.
Searches are case-sensitive:

    print(name.find("S"))           # 5
    print(name.find("s"))           # -1


replace()
replace()   returns a new string with the specified text replaced:

    name = "Tony Stark"


    print(name.replace("Tony Stark", "Iron Man"))
    print(name.replace("Stark", "Iron Man"))
    print(name.replace("T", "Ph"))





Output:

   Iron Man
   Tony Iron Man
   Phony Stark




The original string remains unchanged unless the result is assigned:

    name = name.replace("Tony Stark", "Iron Man")


    print(name)

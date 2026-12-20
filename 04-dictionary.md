# 4. Dictionary
A dictionary stores information as key: value pairs.

    marks = {
         "Math": 95,
         "Physics": 97,
         "Chemistry": 98
    }

    print(marks)


Each key must be unique.

Accessing a value
Use its key inside square brackets:

    print(marks["Physics"])          # 97


Adding a new pair
    marks["English"] = 95


    print(marks)


Updating a value



    marks["Physics"] = 99


    print(marks)


Checking for a key
    print("Math" in marks)             # True
    print("Biology" in marks)          # False


Looping through a dictionary
    for subject in marks:
        print(subject, marks[subject])


Output:

   Math 95
   Physics 99
   Chemistry 98
   English 95




Dictionaries are mutable, so pairs can be added or updated after creation.

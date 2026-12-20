# Practice Exercise 5
Solution 1 - Print unique roll nums




   roll_numbers = [101, 105, 102, 101, 108, 105, 110]


   unique_roll_numbers = set(roll_numbers)


   print("Unique roll numbers:", unique_roll_numbers)


Solution 2 - Search for an employee using Employee ID
   employees = [
       (101, "Alice", 50000),
       (102, "Bob", 65000),
       (103, "Charlie", 45000)
   ]


   search_id = int(input("Enter Employee ID: "))
   found = False


   for employee in employees:
       employee_id = employee[0]


       if employee_id == search_id:
           print("Employee found!")
           print("Employee ID:", employee[0])
           print("Employee Name:", employee[1])
           print("Salary:", employee[2])

           found = True
           break


   if found == False:
       print("Employee not found.")




Python : Part 6

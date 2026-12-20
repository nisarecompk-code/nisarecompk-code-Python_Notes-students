# 2. Sum Program
Convert both inputs into numbers before adding them:

    num1 = int(input("Enter 1st num: "))
    num2 = int(input("Enter 2nd num: "))


    sum = num1 + num2


    print("sum is", sum)


Example:

   Enter the first number: 15
   Enter the second number: 10
   Sum is 25




Avoid using sum as a variable name because Python already has a built-in
function called sum() .
Without int() , inputs are joined as strings. So entering 10 and 20 gives 1020 ,
not 30 .

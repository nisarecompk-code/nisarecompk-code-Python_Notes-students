# 2. Operator Precedence
Operator precedence decides which operation Python performs first.
From highest to lowest:
1. Parentheses: ()
2. Exponentiation: **
3. Unary operators: +x , -x
4. Multiplication and division: * , / , // , %
5. Addition and subtraction: + , -
6. Comparisons: > , < , >= , <= , == , !=
7. Logical not
8. Logical and
9. Logical or

    result = 2 + 3 * 5
    print(result)       # 17


Multiplication is performed before addition.
Use parentheses to change the order:

    result = (2 + 3) * 5
    print(result)       # 25


Operators at the same level are generally evaluated from left to right:

    print(20 / 5 * 2)          # 8.0


Exponentiation is evaluated from right to left:

    print(2 ** 3 ** 2)         # 2 ** 9 = 512


Use parentheses whenever they make an expression clearer.

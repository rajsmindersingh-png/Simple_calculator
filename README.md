a = float(input("Enter num1: "))
op = input("Enter operator (+, -, *, /): ")
b = float(input("Enter num2: "))
 
if op == "+": print(a + b)
elif op == "-": print(a - b)
elif op == "*": print(a * b)
elif op == "/": print(a / b)
else: print("Invalid operator")

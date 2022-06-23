So the answer to today's homework was:

```python

operator = input("What is your operation? (+,-,*,/): ")
num1 = float(input("What is your first number? : "))
num2 = float(input("What is your second number? : "))


if operator == "+":
	output = num1 + num2
elif operator == "-":
	output = num1 - num2
elif operator == "*":
	output = num1 * num2
else:
	output = num1 / num2

print("The output of this operation is", str(output)+".")

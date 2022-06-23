So the answer to today's homework was:

```python

def hcf(x, y):
	if x < y:
		# this is to standardize that x must be larger than or equal to y
		x, y = y, x # swaps both numbers. This is known as multiple assignment, where x and y are assigned each other's values at the same time.
		
	while y != 0:
		x, y = y, x % y
	return x

operator = input("What is your operation? (+,-,*,/): ")
num1 = float(input("What is your first number? : "))
num2 = float(input("What is your second number? : "))


if operation == "+":
	output = num1 + num2
elif operation == "-":
	output = num1 - num2
elif operation == "*":
	output = num1 * num2
elif operation == "/":
	output = num1 / num2
else:
	integer_component = num1 // num2
	numerator = num1 % num2
	denominator = num2
	# denominator > numerator ideally
	factor = hcf(denominator, numerator)
	numerator /= factor
	denominator /= factor
	
	output = str(integer_component) + " " + str(numerator) + "/" + str(denominator)
	
	
	
print("The output of this operation is", str(output)+".")

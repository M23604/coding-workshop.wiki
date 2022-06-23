So the answer to today's homework was:

```python
def hcf(x, y):
	if x < y:
		# this is to standardize that x must be larger than or equal to y
		x, y = y, x # swaps both numbers. This is known as multiple assignment, where x and y are assigned each other's values at the same time.
		
	while y != 0:
		x, y = y, x % y
	return x

def calculator():
    print("===============")
    print("# Calculator! #")
    print("===============")

    operator = input("What is your operation? (+,-,*,/,%,q): ")

    while operator != "q":
        num1 = int(input("What is your first number? : "))
        num2 = int(input("What is your second number? : "))


        if operator == "+":
                output = num1 + num2
        elif operator == "-":
                output = num1 - num2
        elif operator == "*":
                output = num1 * num2
        elif operator == "/":
                output = num1 / num2
        else:
                integer_component = num1 // num2
                numerator = num1 % num2
                denominator = num2
                # denominator > numerator ideally
                factor = hcf(denominator, numerator)
                numerator /= factor
                denominator /= factor
                
                output = str(int(integer_component)) + " " + str(int(numerator)) + "/" + str(int(denominator))

        print("The output of this operation is", str(output)+".")
        
        operator = input("What is your next operation? (+,-,*,/,%,q): ")

    print("Terminated!")
            

calculator()


"""
Expected Output:


===============
# Calculator! #
===============
What is your operation? (+,-,*,/,%,q): /
What is your first number? : 5
What is your second number? : 3
The output of this operation is 1.6666666666666667.
What is your next operation? (+,-,*,/,%,q): +
What is your first number? : 5
What is your second number? : 3
The output of this operation is 8.
What is your next operation? (+,-,*,/,%,q): %
What is your first number? : 5
What is your second number? : 3
The output of this operation is 1 2/3.
What is your next operation? (+,-,*,/,%,q): q
Terminated!
"""


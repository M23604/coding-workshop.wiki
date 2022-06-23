So the answer to today's homework was:

```python
def hcf(x, y):
    while y != 0:
        # Replaces x with y, y with remainder
        r = x % y
        x = y
        y = r

    # When y becomes 0, x remains as HCF :)
    return x

def calculator():
    # Starting Greetings
    print("===============")
    print("# Calculator! #")
    print("===============")

    # To make the questions different
    operator = input("What is your operation? (+,-,*,/,%,q): ")

    while operator != "q":
        # Ask for numbers (and typecast to int)
        num1 = int(input("What is your first number? : "))
        num2 = int(input("What is your second number? : "))

        # Parse operators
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

            values = []

            if integer_component != 0:
                values.append(str(integer_component))

            if numerator != 0:
                # denominator > numerator ideally
                factor = hcf(denominator, numerator)
                numerator //= factor
                denominator //= factor
                values.append(str(numerator) + "/" + str(denominator))

            if len(values) == 0:
                values.append("0")

            output = " ".join(values)

        print("The output of this operation is", str(output)+".")

        operator = input("What is your next operation? (+,-,*,/,%,q): ")

    print("Terminated!")
            

calculator()


# Expected Output:
"""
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

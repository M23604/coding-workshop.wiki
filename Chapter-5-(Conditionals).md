## Program Flow

So far, you've learned the fundamental building blocks of Python. That means you can make simple processes, such as this Addition Calculator shown below:

```py
print("Addition Calculator")
num_1 = int(input("Enter number 1: "))
num_2 = int(input("Enter number 2: "))
result = num_1 + num_2
print("The answer is " + str(result))
```

Like every program you have made before, the above lines of code will run from the topmost line to the bottommost line, in that order, and every single line will be run. 

However, for many programs, we will not want every single line to run -- sometimes, we will want the program behavior to change based on the user's input, or a particular value of a variable. For example, if we wanted the calculator to be able to calculate an operation of the user's choosing, there would be no way to do it using what we have learned so far. An example of a (feeble) attempt at doing so can be seen below:

```py
#Python runs all the lines in order. The final value of result will always be num_1 divided by num_2, since it replaces the previous values in the last line
result = num_1 + num_2
result = num_1 - num_2
result = num_1 * num_2
result = num_1 / num_2
```

To model more complex behavior, we will need techniques that allow us to skip lines, or run some lines more than once. In this chapter as well as the subsequent two, you will learn these techniques.

## Conditionals and Conditions

In this chapter, we will be looking at conditionals -- that is, making some code run only if some condition is satisfied. Before we look at the syntax of doing so, we need to understand how to define conditions. In Python, conditions should always resolve to a boolean value -- True if the condition is met and False if it is not. 

A vast majority of conditions you will encounter will involve comparisons, such as checking whether a number is more than a certain value, or if a user submitted password is equal to the correct password. In Python, there are six comparison operators, as shown below:

| Operation               | Symbol        | Example that yields True | Example that yields False |
|-------------------------|---------------|--------------------------|---------------------------|
| Equal                   |<code>==</code>|<code>(1 + 2) == 3</code> |<code>"abc" == "ab"</code> |
| Not Equal               |<code>!=</code>|<code>1 != 2</code>       |<code>0 != False</code>    |
| More Than               |<code>></code> |<code>4 > 3.5</code>      |<code> "a" > "b"</code>    |
| More Than or Equal To   |<code>>=</code>|<code>5 + 4 >= 9</code>   |<code> 11 - 5 >= 6.1</code>|
| Less Than               |<code><</code> |<code>2.25 < 2.4</code>   |<code> "abcd" < "a"</code> |
| Less Than or Equal To   |<code><=</code>|<code>2 + 3 <= 5.5</code> |<code> True <= False</code>|

As can be seen in the above table, non-numerical types (<code>str</code> and <code>bool</code>) have some interesting properties when comparison operators are used on them. 
- <code>str</code> variables are compared based on lexicographical order, or to put it simply, the order they would appear in a dictionary. The first character is compared, and the one that comes first in the alphabet is considered to be less than the other. If they are the same, the second character is compared, and so on. Note that this assumes uniform case and that we are comparing letters -- the process gets more complicated with non-alphabetic characters and will not be explained here.
- <code>bool</code> variables are converted to numerical values: <code>True</code> is given 1 and <code>False</code> is given 0. Hence, the statements <code>True == 1</code>, <code>False < 0.5</code> and <code>True > False</code> will give True. However, usage of this behavior is not advised as it can be confusing to whoever is trying to read your code.

Attempting to compare strings to numerical values will yield an error:
```py
>>> 1 < "a"
Traceback (most recent call last):
  File "<pyshell#10>", line 1, in <module>
    1 < "a"
TypeError: '<' not supported between instances of 'int' and 'str'
```


The structure of an if statement goes:
```py
if(condition):
    #These lines will only execute if condition is True
```

So now we can write our calculator program:
```py
print("All-Purpose Calculator")
num_1 = int(input("Enter number 1: "))
num_2 = int(input("Enter number 2: "))
operation = input("Enter operation (+,-,*,/): ")
if(operation == "+"):
    result = num_1 + num_2
if(operation == "-"):
    result = num_1 - num_2
if(operation == "*"):
    result = num_1 * num_2
if(operation == "/"):
    result = num_1 / num_2
print("The answer is " + str(result))
```

This works! But we can simplify it with the **else statement** :
```py
if(condition):
    #These lines will only run if condition is True
else:
    #These lines will only run if condition is False
```

Since the only four options are +, -, * or /, we need not check in the last if statement if `operation == "/"` . We can just assume it is "/", since there are no other options.
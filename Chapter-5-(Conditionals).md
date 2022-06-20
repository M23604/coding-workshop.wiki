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

Other than comparison operators, another commonly used condition is that using the <code>in</code> keyword. The <code>in</code> keyword can only be used for certain types, the only relevant one for us right now being <code>str</code>. Below shows some examples of how the <code>in</code> keyword behaves:

```py
>>> "abc" in "abcd"
True
>>> "abcd" in "abdc"
False
```

## The <code>if</code> statement


The structure of an <code>if</code> statement goes:

```py
if(condition):
    #These lines will only execute if condition is True
```

Note that the spaces before the lines of code inside the if statement **are** important! Python uses the tab character to distinguish between sections of your code, known as __blocks__. Essentially, using tabs before the relevant lines of code is how Python knows whether you want the line to always run, or to only run as part of the condition. Similarly, do not forget the colon (:) after the <code>if</code> statement, as it tells Python that you are beginning the <code>if</code> block. If you remember the colon, Python should indent the lines that follow for you.

A simple example is shown below:

```py
>>> a = 1
>>> if a == 1:
        print("The condition is true!")
The condition is true!
```

## The <code>elif</code> statement

<code>elif</code> is short for "else if". These statements must be placed after an <code>if</code> statement, and code within the <code>elif</code> block will run only if the condition for all above <code>if</code> and <code>elif</code> blocks are False __and__ their own condition is true. For example:

```py
>>> a = 3
>>> if a < 4: 
        print("a is less than 4")
    elif a < 5:
        print("a is less than 5")
a is less than 4
```

In the above example, the condition <code>a < 4</code> is found to be True, so the code within the <code>if</code> block runs. Consequently, the entire <code>elif</code> block is skipped, and the second message is not printed, despite the condition <code>a < 5</code> being True. Hence, in the following example:

```py
>>> a = 3
>>> if a == 4: 
        print("a is equal to 4")
    elif a < 4:
        print("a is less than 4")
a is less than 4
```

The first condition of <code>a == 4</code> is False, so Python continues and checks the condition for the elif block <code>a < 4</code>, which is found to be True. Hence, the second statement is printed.

At the beginning of this section, it was mentioned that <code>elif</code> blocks will run if all above blocks have their conditions False. Indeed, after the initial <code>if</code> block, you may have as many <code>elif</code> statements as you want, which will be checked in order. Another way of remembering this is that only the first block that Python comes across with its condition met will be run -- anything that comes after will be immediately skipped.

For example, you could run the following code to check if a user input value is higher or lower than a certain number:
```py
ans = 40
guess = int(input("Guess a whole number between 1 and 100: "))
if guess > ans:
    print("Too high!")
elif guess < ans:
    print("Too low!")
elif guess == ans:
    print("Correct!")
```

## The <code>else</code> statement

Notice that in the above example, by the time we reach the condition <code>guess == ans</code>, it must always be True, since the guessed value is not higher than or lower than the correct answer. Thus, in such a scenario, we can instead use an <code>else</code> block.

You may choose to write an <code>else</code> block after your <code>if</code> statement as well as as many <code>elif</code> statements as you wish. The <code>else</code> block will run if none of the previous statements have run: it is identical to an <code>elif</code> statement with condition of simply True. Since nothing after the <code>else</code> block will ever run (remember the rule of only one block in the whole chain ever running), the <code>else</code> block must be placed at the end.

The above example changed to use an <code>else</code> block would look like the following:

```py
ans = 40
guess = int(input("Guess a whole number between 1 and 100: "))
if guess > ans:
    print("Too high!")
elif guess < ans:
    print("Too low!")
else:
    print("Correct!")
```

With that, you have learned the whole <code>if-elif-else</code> structure of conditional blocks!


## Agenda
1) What is a function?
	1.1) Concept of Functions
	1.2) Defining a Function
	1.3) Calling a Function
2) Functions as Objects
3) Example Functions


## What is a Function?

### Concept of Functions
A function a block of code that can be "Called", or run, by other pieces of code. While this may not at first seem very useful, it enables Code Reuse, which is the practice of writing as little unnecessary code as possible to achieve a given outcome.

For example, instead of writing out code to say "Hello World!", we can instead define a function named say_hello_world, and call it every time we want to say "Hello World!".

### Defining a Function
Functions are defined by the keyword def, as below:

`def say_hello_world():`

Note the round brackets (parentheses). These will be important later. Now, for the rest of the code.

```
def say_hello_world():
	print("Hello World!")
```

Now, let's use a more serious example.

Say that you want to write a piece of code to do some math, and have to work with geometry. As you may have learned in Primary School, the Pythagorean Theorem is very useful when trying solve mathematics concerning triangles. Problem is, it's a bit of a hassle to type out. Let's fix that, shall we?

`def pythagoras(x, y):`

Notice the (x, y) above. Here, x and y are what are known as parameters, which can be thought of as the inputs to the function. In Python, functions can accept almost anything as parameters, though most functions only work for parameters of specific types. In our case, our function will only work if x and y are both some kind of number. Now, for the code.

```
def pythagoras(x, y):
	h = (x*x + y*y) ** 0.5
	return h
```

The "return" keyword specifies what the function chooses to output. However, the "return" keyworld also works as a sort of stop sign, in that it runs after everything in the same line, and stops any lines after it from running. Let's use that information to streamline things.

```
def pythagoras(x, y):
	return (x*x + y*y) ** 0.5
```

## Calling a Function
Once a function has been defined, it must naturally be called where needed. This is generally done by typing in the function's name, along with any parameters in parentheses. For example:

```
print(pythagoras(3, 4))
#this prints "5"
```

Function calls can also be used to assign values to variables.

```
hypotenuse = pythagoras(3, 4)
print(hypotenuse)
#this prints "5"
```

A function that returns multiple variables at once returns them in the form of a list, which can frequently
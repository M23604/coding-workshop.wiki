# Homework Exercise (Day 2)

Your task:

Design a very simple calculator that takes the following input first:

```
What is your operation? (+,-,*,/): <input here>
```

<details><summary>Hint #1</summary>
<p>
As you learnt with conditionals, this is actually really easy. All you have to do is run it through a control flow like this:

```python
if operation == "+": do something
elif operation == "-": do something
elif operation == "*": do something
else: do something
```
</p>
</details>


Followed by this, it takes the values on the left and right as follows:

```
What is the first number? : <input here>
What is the second number? : <input here>
```

<details><summary>Hint #2</summary>
<p>
If you don't remember how to take inputs and typecasting, the following is representative of what you need to do:

```python
num = float(input("What is your ______ number? : "))
```
</p>
</details>

Then print out the output:

```
The output of this operation is <output here>.
```

<details><summary>Hint #3</summary>
<p>
How do we add a <code>"."</code> right after the output?
	
Basically, you need the typecast the output to <code>str</code>.

Essentially:

```python
print("The output of this operation is", str(output)+".")
```
</p>
</details>

Note: the numbers should support up till decimal point numbers. If you want to try further, try implementing this same feature for **complex** numbers.


Ideal case:

```
What is your operation? (+,-,*,/): +
What is the first number? : 5
What is the second number? : 3
The output of this operation is 8.
```




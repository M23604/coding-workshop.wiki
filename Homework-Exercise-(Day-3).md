So you've just completed the calculator exercise from yesterday...

Now let's get more creative.

Give an option for fraction via the symbol "%".

If the user inputs this symbol and puts in any two numbers, the output should ideally be a mixed number.

```
What is your operation? (+,-,*,/,%): %
What is the first number? : 5
What is the second number? : 3
The output of this operation is 1 2/3.
```

<details><summary>Hint for `%` operator to be implemented</summary>
<p>
Remember if you have two numbers `a` and `b`, and `a > b`, then `a = q * b + r`. You can derive `q` via the `//` operator and `r` via the `%` operator.
	
Hence, `a/b = q r/b`
	
Example:
```python
integer_component = a // b
numerator = a % b
denominator = b
```
</p>
</details>

Hint: think about it, do the `//` and `%` operations help you here in any way?

In some cases, the fraction may not be simplified. Hence, we need to find the Highest Common Factor of the two numbers in the numerator and denominator.

This can be achieved via the Euclidean Algorithm. If you don't know what that is, don't worry.

Basically, if you have any two numbers $a$ and $b$ (given $a > b$), you can represent the two numbers as follows:

$$
a = q \times b + r
$$

Basically, the algorithm states that the $hcf(a, b) = hcf(b, r)$

If $r = 0$, then $hcf(a, b) = b$.


<details><summary>Hint for Implementing HCF</summary>
<p>
We realise this is really, really challenging to implement. Hence, here is our implementation of the $hcf$ function. Basically, $r$ can be computed via the `%` operator.

```python
def hcf(x, y):
	if x < y:
		# this is to standardize that x must be larger than or equal to y
		x, y = y, x
		
	while y:
		x, y = y, x % y
	return x
```
</p>
</details>


Now that you know what variables are and what data they can store, it is time to introduce **types**, which denotes what
sort of data a variable contains.

## Some Type of Way

| Type                  | Name           | Description                                                                                  | Example                                                       |
|-----------------------|----------------|----------------------------------------------------------------------------------------------|---------------------------------------------------------------|
| <code>int</code>      | Integer        | Whole numbers                                                                                | <code>1</code>, <code>-4</code>                               |
| <code>float</code>    | Floating point | Numbers with a decimal point                                                                 | <code>0.202</code>, <code>1.0</code>                          |
| <code>bool</code>     | Boolean        | A logical value of either <code>True</code> or <code>False</code> only                       | <code>True</code>, <code>False</code>                         |
| <code>str</code>      | String         | An ordered sequence of characters                                                            | <code>"Hello!"</code>, <code>"θοθ"</code>, <code>"312"</code> |
| <code>NoneType</code> | None, or null  | A null value, which is different from <code>0</code>, <code>""</code>, or <code>False</code> | <code>None</code>                                             |

...and many more...

But these four types are the most common ones that you will meet.

> Python is a **dynamically typed** (or untyped) language (as opposed to statically typed ones), which means that variables do not have a pre-set type, and can change types throughout the code. This also means that the coder does not need to define the type upon instantiating it. In other words, something like <code>int a = 1</code> is not just unnecessary in Python; it throws an error!
> 
> ```py
> >>> a = 1
> >>> type(a)
> <class 'int'>
> >>> a = True
> >>> type(a)
> <class 'bool'>
> ```

### <code>int</code> and <code>float</code>

These types should be quite familiar as you have seen in earlier sections.

```py
>>> a = 1
>>> type(a)
<class 'int'>
>>> a += 0.1
>>> a
1.1
>>> type(a)
<class 'float'>
```

In the above example, you can see that when variables are instantiated as whole numbers, their assigned type is <code>int</code>. However, once operations (e.g. addition, multiplication) with variables of type <code>float</code> are performed on them, the original variable becomes a <code>float</code> too.

However, do note that all divisions () result in a <code>float</code> output.

```py
>>> type(4 / 2)
<class 'float'>
```

### <code>bool</code>

This section should be the most _logical_; the only possible <code>bool</code> values are <code>True</code> and <code>False</code>!

> Note that <code>True</code> and <code>False</code> must be capitalised!

There are still some things to introduce, though, and these are the **boolean operators** <code>and</code>, <code>or</code>, and <code>not</code>.

| <code>a</code>     | <code>b</code>     | <code>a and b</code> | <code>a or b</code> |
|--------------------|--------------------|----------------------|---------------------|
| <code>True</code>  | <code>True</code>  | <code>True</code>    | <code>True</code>   |
| <code>True</code>  | <code>False</code> | <code>False</code>   | <code>True</code>   |
| <code>False</code> | <code>True</code>  | <code>False</code>   | <code>True</code>   |
| <code>False</code> | <code>False</code> | <code>False</code>   | <code>False</code>  |

As for <code>not</code> we have:

```py
>>> not True
False
>>> not False
True
```

Boolean operators also follow similar left-to-right, parenthetical logic to arithmetic operators.

```py
>>> not True and True
False
>>> not False or (True and False)
True
```

### <code>str</code>

Strings are a sequence of characters, which can include digits and non-Latin characters. To define a string, put <code>whatever you want to say</code> between double (or single, just be consistent) quotes, like this: <code>"whatever you want to say"</code>.

> Types are important!
> ```py
> >>> a = "3"
> >>> b = 3
> >>> type(a)
> <class 'str'>
> >>> type(b)
> <class 'int'>
> >>> a + b
> Traceback (most recent call last):
>   File "<pyshell#8>", line 1, in <module>
>     a + b
> TypeError: can only concatenate str (not "int") to str
> ```
> See that we cannot add "3" with 3, as "3" is not of type <code>int</code>; it is a <code>str</code>.

### <code>NoneType</code>

There is only one object that corresponds to this type: <code>None</code>! It is the value of empty variables, or the return value of [functions](https://github.com/M22504/coding-workshop/wiki/Lesson-7-(Functions)) that don't return anything. Nothing much.

### Type Casting

Type casting converts the variable data type into another data type. There are two types of type casting: implicit and explicit.

#### Implicit

Implicit type casting occurs when Python automatically converts the data type by inferring what the user wants.

```py
>>> a = 1
>>> type(a)
<class 'int'>
>>> a += 0.1
>>> a
1.1
>>> type(a)
<class 'float'>
```

This example was shown earlier. See that the <code>type(a)</code> was automatically converted to <code>float</code> after another <code>float</code> 0.1 was added to it.

### Explicit

Explicit type casting is performed by 

https://www.geeksforgeeks.org/type-casting-in-python-implicit-and-explicit-with-examples/
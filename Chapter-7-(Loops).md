A loop is used for executing code multiple times. There are two commonly-used loop types in Python: the `while` and `for` loops.

The `while` loop repeats the code inside it as long as a certain condition is satisfied. Once that condition stops being satisfied, the program continues.
```py
import time
timer = 0 # The while loop requires its variable to be ready!
while timer < 10:
    print("Elapsed time: " + timer + "/10s")
    timer += 1
    time.sleep(1)
print("Timer over")
```

The `for` loop iterates over a sequence. In other words, it will go over each thing in a group of things, and run code once for each one of those things.
```py
import time
for i in range(10):
    print(Elapsed time: " + i + "/10s)
    time.sleep(1)
print("Timer over")
```
In this case, the `range()` function serves as a group of things - a list of numbers from 0 to 9. Remember, Python starts counting from 0.
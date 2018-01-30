## def statements
* def is a built-in keyword telling Python you are about to create a function.


```
def is_prime(num):
    """
    INPUT: A number
    OUTPUT: A print statement whether or not the number is prime.
    """
    for n in range(2,num):
        # print n
        if num%n == 0:
            print 'Not Prime'
            break
    else:
        print 'The number is prime!'

```


## lambda expressions
* Lambda expressions allow us to create "anonymous" functions.  
This basically means we can quickly make ad-hoc functions without needing to properly define a function using def.

* Lambda's body is a single expression, not a block of statements.

```
def square(num):
    result = num**2
    return result


square(2)
```

```
def square(num):
    return num**2


square(4)
```

```
def square(num): return num**2

square(3)
```

```
square2 = lambda num: num**2

square2(10)
```

* Check if a number is even
```
even = lambda num: num%2 == 0

even(4)     True
```

* Grab the first character of a string
```
first = lambda s: s[0]

first('hello')     'h'
```

* example - Unique list
```
def unique_list(l):
    x = []
    for a in l:
        if a not in x:
            x.append(a)
    return x
```

* example - Finding Title words
```
k = "The quick brown fox jumps over the lazy dog"
for c in k.split():
    print c, c.istitle()
```

* example - reduce 

```
digits_to_num([3,4,3,2,1]) >>> 34321

def digits_to_num(digits):
    return reduce(lambda x,y: x*10+y,digits)
```

```
l = [3,4,3,2,1]

def digits_to_num(digits):
    a = 1
    s = 0
    for item in digits:
        s = item*10**(len(l)-a) + s
        a = a + 1
    return s

digits_to_num(l)   >>> 34321
```


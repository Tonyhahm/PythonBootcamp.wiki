## Decorators 
Decorators can be thought of as functions which modify the functionality of other function. They help your code shorter and more "Pythonic"


* Functions as Arguments  
how to pass functions as arguments into other functions

```
def hello():
   return 'Hi John!'

def other(func):
   print 'Other code would go here'
   print func()
```

```
other(hello)
```
Other code would go here  
Hi John!
<t> <\t>
* Creating a Decorator

```
def new_decorator(func):

    def wrap_func():
        print "Code would be here, before executing the func"

        func()

        print "Code here will execute after the func()"

    return wrap_func

def func_needs_decorator():
    print "This function is in need of a Decorator"
```
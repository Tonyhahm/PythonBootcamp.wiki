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


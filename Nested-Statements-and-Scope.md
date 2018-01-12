## How Python deals with the variable names you assign.  
When you create a variable name in Python the name is stored in a name-space.  
Variable names also have a **scope**, the scope determines the visibility of that variable name to other parts of your code.

```
x = 25

def printer():
    x = 50
    return x

print x
print printer()
```

## the idea of scope can be described by 3 general rules.  
1. Name assignments will create or change local names by default.
2. Name references search (at most) four scopes, these are:  
   * local  
   * enclosing  
   * global
   * built-in
3. Names declared in global and nonlocal statements map assigned names to enclosing module and function scopes.

## LEGB Rule.
   * **local** - Names assigned in any way within a function (def or lambda), and not declared global in that function.  
   * **enclosing function locals** - Name in the local scope of any and all enclosing functions (def or lambda), from inner to outer. 
   * **global** (module) - Names assigned at the top-level of a module file, or declared global in a def within the file.
   * **built-in** (Python) - Names preassigned in the built-in names module: open, range, Syntax Error,

```
name = 'This is a global name'

def greet():
    # Enclosing function
    name = 'Sammy'
    
    def hello():
        print 'Hello '+name
    
    hello()

greet()
```


## checking what are current local and global bariables.
   * globals() 
   * locals() 

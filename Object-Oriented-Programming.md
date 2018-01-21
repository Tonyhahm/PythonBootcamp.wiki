## Objects
* everything is an object in Python

## Class
* Simply a logical grouping of data and functions   
* The user defined objects are created using the class keyword. The class is a blueprint that defines a nature of a future object. From classes we can construct instances.
* An instance is a specific object created form a particular class.


_# Create a new object type called Sample_
```
Class Sample (object):
   pass


print type([])       <type 'list'>
```   

_# Instance of Sample_
```
x = Sample()

print type(x)        <class '__main__.Sample'>
```
* Inside of the class, we can define class attributes and methods.   
An **attribute** is a characteristic of an object.    
A **method** is an operation we can perform with the object.
For example we can create a class called Dog.   An attribute of a dog may be its breed or its name, while a method of a dog may be defined by a .bark() method which returns a sound.


## Atributes
* the syntax for creating an attribute is: self.attribute = something  
There is a special method called: __init__()  
This method is used to initialize the attributes of an object.

```
Class Dog (object):  
   def __init__(self,breed):
      self.breed = breed

sam = Dog(breed= 'Lab')
frank = Dog(breed='Huskie')

sam.breed       'Lab'
frank.breed     'Huskie'
```

* Class object attributes
```
class Dog(object):
   # Class Object Attribute
   species = 'mammal'
   def __init__(self,breed,name):
      self.breed = breed
      self.name = name

sam = Dog('Lab','Sam')

sam.name         'Sam'
sam.breed        'Lab'
sam.species      'mammal'
```

## Methods
* Methods are functions defined inside the body of a class. They are used to perform operations with the attributes of our objects.  

```
class Circle(object):
   pi = 3.14
   
   # Circle get instantiated with a radius (default is 1)
   def __init__(self,radius=1):
      self.radius = radius

   # Area method calculates the area. Note the use of self.
   def area(self):
      return self.radius * self.radius * Circle.pi

   # Method for resetting Radius
   def setRadius(self, radius):
      self.radius = radius
   
   # Method for getting radius (Same as just calling .radius)
   def getRadius(self):
      return self.radius

c = Circle()

c.setRadius(2)
print 'Radius is: ', c.getRadius()
print 'Area is: ',c.area()
```

## Inheritance
* inheritance is a way to form new classes using classes that have already been defined. The newly formed classes are called derived classes, the classes that we derive from are called base classes 


## Self?
* It's the instance.  
how you withdraw money from a Customer object (which we'll call self) and a dollar figure (which we'll call amount).  
self is the instance of the Customer that withdraw is being called on.  
`jeff.withdraw(100.0)` is just shorthand for `Customer.withdraw(jeff, 100.0)`


```
class Customer(object):
    """A customer of ABC Bank with a checking account. Customers have the
    following properties:

    Attributes:
        name: A string representing the customer's name.
        balance: A float tracking the current balance of the customer's account.
    """

    def __init__(self, name, balance=0.0):
        """Return a Customer object whose name is *name* and starting
        balance is *balance*."""
        self.name = name
        self.balance = balance

    def withdraw(self, amount):
        """Return the balance remaining after withdrawing *amount*
        dollars."""
        if amount > self.balance:
            raise RuntimeError('Amount greater than available balance.')
        self.balance -= amount
        return self.balance

    def deposit(self, amount):
        """Return the balance remaining after depositing *amount*
        dollars."""
        self.balance += amount
        return self.balance
```

`jeff = Customer ('Jeff Knupp', 1000.0)`
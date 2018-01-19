## Objects
* everything is an object in Python

## Class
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




Welcome to the PythonBootcamp wiki!


## Dictionaries
Constructing a Dictionary
* Make a dictionary with {} and : to signify a key and a value  
`my_dict = {'key1':'value1','key2':'value2'}`  
`my_dict = {'key1':123,'key2':[12,23,33],'key3':['item0','item1','item2']}`

* Subtract 123 from the value  
`my_dict['key1'] = my_dict['key1'] - 123`
* Set the object equal to itself minus 123  
`my_dict['key1'] -= 123`    
output = -123
   
  
## Tuples
You would use tuples to present things that shouldn't be changed, such as days of the week, or dates on a calendar.  


Constructing Tuples  
* mix object types  
`t = ('one',2)`  

Basic Tuple Methods
* Use .index to enter a value and return the index  
`t.index('one')`  
0  
* Use .count to count the number of times a value appears  
`t.count('one')`  
1


## Files  
Python has a built-in open function that allows us to open and play with basic file types. 


iPython Writing a file  
* overwrite test.txt  
`%%writefile test.txt`   
`Hello, this is a quick test file`
    
  
Python Opening a file
* Open the text.txt we made earlier  
`my_file = open('test.txt')`  
  


## Set and Booleans
Set: Sets are unordered collection of unique elements.
* set() function  
`x=set()`  
* we add to sets with the add() method   
`x.add()`
* Create a list with repeats  
`l = [1,1,1,2,2,2,2,3,3,3,4]`  
* Cast as set to get unique values  
`set(l)`   {1, 2, 3, 4}

Booleans: Python comes with Booleans (with predefined True and False displays that are basically just the integers 1 and 0).
* Set object to be a boolean  
`a = True`

* None placeholder  
`b = None`  



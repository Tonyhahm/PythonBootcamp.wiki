## List  - to add in if statements
* check for even numbers in a range
```
lst = []

for number in range(11):
    if number %2 == 0:
        lst.append(number)  
```

```
lst = [number for number in range(11) if number % 2 ==0 ]  
```
## python VS. Other Languages  
* version1 (Other)  
`if (a>b) {`  
`a = 2;`  
`b = 4;`  
`}`  


* version2 (python)  
`if a>b:`  
`a = 2`  
`b = 4`  

## if,elif,else statements
* syntax  
if case1:  
<em>perform action1</em>  
elif case2:  
    perform action2  
else:   
    perform action 3  

```
money = 1
if money:
   print 'gogogo'
else:
   print 'stop' >>>  gogogo
```


```
money = 0
if money:
   print 'gogogo'
else:
   print 'stop' >>> stop
```

```
money = ''
if money:
   print 'gogogo'
else:
   print 'stop' >>> stop
```

```
money = ' '
if money:
   print 'gogogo'
else:
   print 'stop'  >>>  gogogo
```


```
def my_max(lst):
    max_val = lst[0]
    for item in lst:
        if item > max_val:
            max_val = item
    return max_val
```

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
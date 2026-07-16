# Solid-Diamond-Alphabet-Pattern-using-Python
n=int(input("enter a number:") )
for i in range(n):
    print(" "*(n-i-1),end="")
    for j in range(i+1):
        print(chr(65+j),end = " ")
    print()
for i in range(n-2,-1,-1):
    print(" "*(n-i-1),end="")
    for j in range(i+1):
        print(chr(65+j),end = " ")
    print() 

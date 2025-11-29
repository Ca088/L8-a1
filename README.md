n=int(input("Enter a number: "))
sum=0
for i in range(1,n+1):
    sum=sum+i
    print("Sum=")
#a2
s1=input("Enter a string: ")
s2=""
for I in s1:
    s2=I+s2
print("The reverse string is ",s2)
#a3
n=int(input("Enter last number in reverse: "))

print("reversed order series: ")
for i in range(n,0,-1):
    print(i,end="  ")

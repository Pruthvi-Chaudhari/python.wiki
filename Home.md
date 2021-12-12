1]Write a python program to check whether the age entered is eligible for vote or not.----------
age=int(input("Enter your age:"))
if age>=18:
  print("You are eligible to vote")
else:
  print("You are NOT eligible to vote")



2]Write a program to print the multiplication table using for loop and range function----------
num=int(input("Enter a number:"))
for i in range(1,11):
  print(num," X ",i," = ",num*i)



3]Write a python program to show the basic operations of a calculator (Addition, Subtraction, Multiplication, Division)------------
num1= int(input("Enter a number:"))
num2= int(input("Enter a number:"))
print("CALCULATOR")
print("***********")
choice=int(input("Choose from the following options 1 for Addition, 2 for Subtraction, 3 for Multiplication, 4 for Division"))
if choice==1:
  result=num1+num2
  print("The result of the selected operation is ",result)
elif choice==2:
  result=num1-num2
  print("The result of the selected operation is ",result)
elif choice==3:
  result=num*-num2
  print("The result of the selected operation is ",result)
elif choice==4:
  result=num1/num2
  print("The result of the selected operation is ",result)
else:
  print("Choose 1/2/3/4 only")
  



4]Calculate the sum of first 10 natural numbers using while loop----------
n=int(input("Enter a number : "))     
sum=0                                 
i=1                                   
while i<=n :
  sum = sum + i                       
  i=i+1                               
print("The sum of natural numbers is ", sum)


5]Given a list of numbers L=[1,1,2,3,4,5,3,6,7,4,3] Write a proram to accept a number from the user and print its frequency.-------
L=[1,1,2,3,4,5,3,6,7,4,3] 
n=int(input("Enter a Number"))
c=L.count(n)
print(n,"is present",c,"times in the List")


6]Given a list as L=['gita','mita','lina','nina','sita','bina','dina'] Using slicing print every alternate name starting with gita-------
L=['gita','mita','lina','nina','sita','bina','dina']
print(L[::2])

7]Given a list as L=[3,4,5,6,7] having 5 numbers.Write code to print the middle 3 numbers (i.e--> 4 5 6) using negative indexing.---------
L=[3,4,5,6,7]
print(L[-4:-1])


8]Given a tuple as T=(1,2,3,4,5,6).Copy element 4 and 5 from this tuple to a new tuple T1.------------
T=(1,2,3,4,5,6)
T1=T[3:5]
print(T1)


9]Write a program to accept the cost price and discount(%) from the user and print the sale price.--------
cprice=int(input("Enter price:"))
dp=int(input("Ente discount %:"))
discount=cprice*(dp/100)
sp=cprice-discount
print("Cost Price=",cprice)
print("Discount",discount)
print("Selling Price",sp)


10]Write a program to accept 2 numbers from the user and swap them.---------
a=int(input("Enter number 1-->"))
b=int(input("Enter number 2-->"))
print("Original numbers")
print("a=",a,"b=",b)
a,b=b,a
print(" After Swapping")
print("a=",a,"b=",b)




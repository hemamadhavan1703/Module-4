# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula:  
   Area = pi *r^2 
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program
```
import math

class cse:
    def mech(self, r):
        area = math.pi * r * r
        print("Area of the circle:", area)

radius = float(input("Enter the radius: "))

obj = cse()
obj.mech(radius)
```

## Output
<img width="347" height="55" alt="image" src="https://github.com/user-attachments/assets/3f33099a-87d4-4b6c-a7a6-9b7e3c02a441" />

## Result
Thus, the Python program to calculate the area of a circle using a class named cse and a method named mech was successfully executed.

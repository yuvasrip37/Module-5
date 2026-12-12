# # Constructors in Python: Welcome Message with Student Name

## 🎯 Aim
To write a Python program that creates a **Student** class with a **default constructor** and a method to display a welcome message along with the student’s name provided by the user.

## 🧠 Algorithm
1. **Get user input**: Accept the student's name from the user.
2. **Define the class**: Create a class `Student` with a default constructor (`__init__`).
3. **Default Constructor**: In the constructor, assign the user input (student name) to an instance variable `self.a`.
4. **Display Message**: Define a method `show` that prints "This is non-parameterized constructor" and a welcome message with the student’s name.
5. **Execute the Program**: Instantiate the `Student` class and call the `show` method.

## 🧾 Program
class Student:
    def __init__(self, name):
        self.a = name

    def show(self):
        print("This is non-parameterized constructor")
        print(f"Welcome, {self.a}!")


student_name = input("Enter the student's name: ")
s1 = Student(student_name)
s1.show()

## Output
Enter the student's name: Yuvasri
This is non-parameterized constructor
Welcome, Yuvasri!

## Result
Thus, a Python program defining a `Student` class with `__init__` storing the user-provided student name in `self.a` and a `show` method displaying `"This is non-parameterized constructor"` along with a welcome message was written and executed successfully, and the output was verified.

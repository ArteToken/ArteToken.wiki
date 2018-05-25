This article will explain what the hek are **Getters** and **Setters**

***
So we have class called car, here, object as usual. The init method  takes in self as usual, a w and a d.
So this object gets initialized with two parameters. And we assign the wheels data attribute to the first one, and doors data attribute to the second one. And then we're going to also assign the color data attribute to be the empty string.
```python
class Car(object):
  def __init__(self,w,d):
    self.wheels = w
    self.doors = d
    self.color =""

```
And I'm giving you four choices here, which of the below is a getter method for the number of wheels?

* A
```python
   def get_wheels():
     return wheels

```
* B
```python
   def get_wheels():
     return self.wheels

```
* C
```python
   def get_wheels(self):
     return wheels

```
* D
```python
   def get_wheels(self):
     return self.wheels

```
This article will explain the **self** variable in **Python**.

***
**Given a Class**
```Python
class Shop(object):
    solvent =  True
    def open_sub(self):
        if solvent:
           print("Sub Opened")


```

First, let me explain the above code in plain English. First of all, we make a class Shop, then we assign it a property "solvent" which is currently true. After that, we assign it a function open_sub(open a subsidiary), if and only "solvent"(financially sound) is True.

**Making a shop**
Now that we have made a class for a Shop, lets actuually make a shop with the name gucci
```Python
>>>shop_gucci = Shop() 
```
Now shop_gucci is a Shop which has a property **solvent** and a function **open_sub**. This time, we can access property solvent by typing:
```Python
>>>shop_gucci.solvent
True
```
**or**
```Python
>>>Shop().solvent
True

```
Now you can see that self refers to the bound variable or object. In the first case it was **shop_gucci** because we had assigned the Shop class to shop_gucci, whereas in the second case, it referred to Shop().
If we have another Shop, say shop_lv, self will know to access the **solvent value of shop_lv** and not shop_gucci.
For the following example.
```Python
>>> shop_lv = Shop()
>>> shop_lv.solvent = False
>>> shop_lv.solvent
False
>>> shop_gucci.solvent
True

```
The first argumet of every class method, including **init**, is a always a reference to the current instance of the class. By conventiion, this argument is always named **self**. 
In the **init** method, self refers to the newly created object;in other class methods, it refers to the instance whose method was called. For example, the below code acts the same as the above code.
```Python
class Shop(object)：
    solvent = True
    def open_sub(this):
        if this.solvent:
           print("Sub Opened")
```

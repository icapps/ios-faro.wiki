We adhere to some principles to write the code that will hopefully will be a delight to use in the future :).

Lets first start with the sketching the problem and then listing our principles.

```
```

# Principle list

## Typely transforming 
1. The type of the object you want to instantiate with data 
## Stylish coding
1. Avoid inheritance where possible
2. Use protocols/interfaces (or whatever you call a file that describes behaviour but does not implement) as much as possible
3. Use objects that have a single task. If an object has multiple tasks try to encapsulate the individual taks in objects that the base object instantiates. 
     * (Or in other words use composition where possible)
4. If an object instantiates other objects to handle specific tasks make it possible to instantiate  those objects with another object that complies to a protocol.
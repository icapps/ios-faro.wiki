We like to have some principles to write code that will be a delight to use in the future :).

Lets first start with the sketching the problem and then listing our principles.

```
                             ****
                           ***  ****
                      ******     * *
                      *           **
                 *******          ** ***   *  ***
               **                               **
               **                                 *
               ***                           * ** **
               *                        *****    ***
                *****                ****
                    ***         *** *
                       *******▲***
                              │
                    ┌ ─ ─ ─ ─ ┼ ─ ─ ─ ─ ─ ┐
                              ▼
    ┌──────────────┐│  ┌──────────────┐   │┌──────────────┐
    │     ...      │   │     JSON     │    │     ...      │
    └──────────────┘│  └──────▲───────┘   │└──────────────┘
                              │
                    │         │           │
                       ┌──────▼───────┐
                    │  │   Adaptor    │   │
                       └──────▲───────┘
                    │         │           │
                              │
                    │  ┌──────▼───────┐   │         ┌──────────────┐
                       │    Object    │   ────────▶ │     Type     │
                    │  └──────────────┘   │         └──────────────┘

                    └ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘

    Created with Monodraw
```

Above you can see how an object gets instantiated from data that is stored in the cloud. We want all the information to instate and object with data (local or from the cloud) in its Type.

# Principle list

## Typely transforming 
1. The type of the object you want to instantiate with data knows how to do that
2. All objects in AirRivet adjust there behaviour according to the type they want to serve.

## Type tasks
A type should handle the following taks
1. Transform any kind of data to its variables
2. Handle data format specific errors and *delegate* if it cannot handle the errors 
3. Provide a viewModel for specific ViewControllers to presents the Type's data. 
    * In iOS this would be a viewModel for a `UITableViewcontroller` or `UICollectionView`, or ...

## Stylish coding
1. Avoid inheritance where possible
2. Use protocols/interfaces (or whatever you call a file that describes behaviour but does not implement) as much as possible
3. Use objects that have a single task. If an object has multiple tasks try to encapsulate the individual taks in objects that the base object instantiates. 
     * (Or in other words use composition where possible)
4. If an object instantiates other objects to handle specific tasks make it possible to instantiate  those objects with another object that complies to a protocol.
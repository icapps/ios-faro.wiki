We like to have some principles to write code that will be a delight to use in the future :). So what should we talk about:

* A Drawing
* Principle list
   * Typely transforming 
   * Type
   * Stylish coding
       * Error handling
 

Lets first start with sketching the problem and then listing our principles.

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

Above you can see how an object gets instantiated from data that is stored in the cloud. We want a Type to have all the information needed to populate an object with data (local or from the cloud).

# Principle list

## Typely transforming 
1. The Type has all the information to populate an object with data (local or from the cloud)
2. All objects in AirRivet adjust their behaviour according to the Type they want to serve.

## Type tasks
A Type should handle the following taks

1. Transform any kind of data to its variables
2. Handle data format specific errors and *delegate* it if the errors can not be handled by the Type. 
3. Provide a ViewModel for specific ViewControllers to presents a collection of said Type. 
    * In iOS this would be a ViewModel for a `UITableViewcontroller` or `UICollectionView`, or ...

## Stylish coding
1. Avoid inheritance where possible
2. Use protocols/interfaces (or whatever you call a file that describes behaviour but does not implement) as much as possible
   * Take a look at the [Modelprotocols](https://github.com/icapps/ios-air-rivet/blob/develop/Pod/Classes/ModelProtocols.swift)
3. Use objects that have a single task.
4. Use composition where possible.
5. Use Generics
6. Use a view model if needed
7. Error handling is done as much as possible with try catch. We have to separate between *Asynchronous* and *Synchronous* error handling

### Error handling
#### Synchronous
Use try catch block from this. And example of a use case is a badly formatted JSON body. This should throw.

### Asynchronous
Asynchronous behaviour is handled with failure closures. We hope to move this in the future to *try catch* when Apple updates the Service stack to allow this.
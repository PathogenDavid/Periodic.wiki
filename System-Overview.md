The main app architecture of the Periodic project can be distilled into three parts:

1. Sifteo Cube Management
2. Element Cube
3. Element Core

# Architecture

## Sifteo Cube Management (main.cpp)

This portion of the app is responsible for listening to Sifteo SDK events and dispatching them to `ElementCube`s. It also manages the `ElementCube`s in general.

Its most important role is that it figured out what elements are involved in a reaction, and dispatches those reactions to each relevant `ElementCube`.

## Element Cube (ElementCube.cpp)

An `ElementCube` wraps an instance of `Element` primarily to provide rendering facilities for that `Element` and to associate it with a specific `Cube`. It also provides some utility methods for managing the state of the element on the cube.

## Element Core (Element.cpp)

An `Element` is primarily responsible for handling the database of available elements on the periodic table. It is also responsible for processing reactions between other elements.

# General Notes

## Static Allocation

Since by default, the Sifteo SDK doesn't have any facilities for dynamic memory allocation, everything needed by the app is allocated statically at compile time. Therefore, reactions manipulate the existing instance of `Element` rather than creating a new `Element` with the relevant attributes.

Because of this, we differentiate elements between raw base elements (which are in the element database) and mutated elements (which are the ones used in reactions.) All mutated elements have an associated raw base element. A mutated element can be reset to default using `Element::ResetToBasicState` or by changing it to a new raw element with one of the `Element::GetRawElement` methods.

As of [v0.2s2](https://github.com/PathogenDavid/Periodic/releases/tag/v0.2s2), some basic dyanmic memory allocation via the ObjectPool class is available. The object pool is detailed in the following section.

If you do attempt to allocate a non-ObjectPool class dynamically (with `new`), you will get the following cryptic error:<br>`EXEC : -!- Slinky error : Taking address of undefined symbol '_Znwm'`

## Dynamic Allocation via ObjectPool

As of [v0.2s2](https://github.com/PathogenDavid/Periodic/releases/tag/v0.2s2), some basic dynamic memory allocation facilities are available via the [ObjectPool class](https://github.com/PathogenDavid/Periodic/blob/master/periodic/ObjectPool.h). This class allows using new and delete to allocate objects from a statically-sized pool. The objects are still allocated statically by the compiler, but it is easier to instantiate and destroy the objects at runtime, which can make code easier to read.

To enable a type to use the object pool, simply include ObjectPool.h and publicly inherit it from the ObjectPool type. You will need to specify your type and the desired size of the object pool.

For example, the following will allow allocating up to 10 instances of SomeObject at runtime.

    class SomeObject : public ObjectPool<SomeObject, 10>
    { /* ... */ }

Note: The ObjectPool has not been tested with child types, and may behave incorrectly if you attempt to do so.

## Standard C Library

Because the Sifteo SDK does not include the standard C library, we don't use any of it. Any standard functions you see, such as `strlen` or `strcmp` are actually implemented within `periodic.cpp`.

_**Therefore:** You should be wary of developing / testing outside of the Sifteo environment as you may develop code that won't compile._
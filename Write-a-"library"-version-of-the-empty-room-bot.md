## Overview

In this part of the assignment, you'll use an existing Scala library to write a Picobot program that can solve the empty-room map. The goals of this part of the assignment are:
   - As a language-implementer, familiarize yourself with the Picobot library, which you'll use to implement an internal DSL.
   - As a language-user, experience some of the pain of using the library to write a program (and so motivate the need for a better way to write programs 😄).

## A Picobot program in Scala

In IntelliJ, open the file `src > main > scala > pioneer > LibraryEmpty`. 

This file contains a basic program that uses the Scala Picobot library. Let's examine the key pieces:

---

```
import picolib._
```

This line imports several pieces of the Scala Picobot library. These pieces let us define rules, load maps, and run the picobot.

---

```
import picolib.displays._
```

This line imports some library elements that let us visualize a picobot as it runs through a map.

---

```
object LibraryEmpty extends PicobotGUIApp
```

This line is how we create a Picobot program, called `LibraryEmpty`. By extending `PicobotGUIApp`, we're creating a graphical application that shows the picobot's progress as it navigate's a map using the program's rules.

---

Each Picobot program in Scala has three important pieces:
  1. **a map**
  1. **a list of rules**
  1. **a call to `run`**

Let's take each part in turn.

### Picobot maps
We can set the map for a Picobot program like so:
  ```
  map = Map(resource("/empty.txt"))
  ```
This line creates a map object, using the Picobot library's `Map` class, which requires a filename that contains the contents of a map. The code then assigns that map object to a variable called `map`. This variable must be defined for every Picobot program.

### Picobot rules
  
  2. **a list of rules**, which we set by assigning a value to the variable `rules`, like so:
  ```
   rules =
    List(
      Rule(
        State(0),
        Surroundings(Anything, Anything, Anything, Anything),
        StayHere,
        State(0)
      )
    )
  ```
  These lines create a `List` that has one element: an instance of the library's `Rule` class. Each `Rule` object has four pieces: a current state, a description of the bot's surroundings, a resulting move to make if the surroundings match, and a new state. (There are more details about how to create rules, below.)
  
  3. **a call to `run`**, which sets the picobot loose in the map, to follow the list of rules.

## Resources

## Next steps
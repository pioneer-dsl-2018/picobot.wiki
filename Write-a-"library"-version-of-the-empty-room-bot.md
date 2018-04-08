## Overview

In this part of the assignment, you'll use an existing Scala library to write a Picobot program that can solve the empty-room map. The goals of this part of the assignment are:
   - As a language-implementer, familiarize yourself with the Picobot library, which you'll use to implement an internal DSL.
   - As a language-user, experience some of the pain of using the library to write a program (and so motivate the need for a better way to write programs 😄).

## A Picobot program in Scala

In IntelliJ, open the file `src > main > scala > pioneer > LibraryEmpty`. 

This file contains a basic program that uses the Scala Picobot library. Let's examine the key pieces.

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
  1. a map
  1. a list of rules
  1. a call to `run`

Let's take each part in turn.

### Picobot maps
We can set the map for a Picobot program like so:
  ```
  map = Map(resource("/empty.txt"))
  ```
This line creates a map object, using the Picobot library's `Map` class, which requires a filename that contains the contents of a map. The code then assigns that map object to a variable called `map`. This variable must be defined for every Picobot program.

### Picobot rules
The rules describe how a bot moves. The picobot library's `Rule` class describes a rule. Each `Rule` has four pieces:
   - a current state
   - a description of the bot's surroundings
   - a resulting move to make if the surroundings match
   - a new state

Here is an example of a rule:
```
Rule(
  State(0), 
  Surroundings(Open, Anything, Anything, Anything),
  North,
  State(0)
)
```

This rule starts in state 0, matches a surroundings where there is no wall to the north, moves the bot one step to the north, and stays in state 0.

More details about rules are below.

#### States 
States are created using the `State` class, which takes a number or a string that corresponds to the name of the state.

#### Surroundings
Surroundings describe the environment around the bot: to the North, East, West, and South.

The `Surroundings` class describes a bot's surroundings. Each `Surroundings` has four parts—one for each of the directions surrounding a bot (i.e., NEWS). The value for each direction can be one of the following:
      - `Open`, which matches if there is no wall in the corresponding direction
      - `Blocked`, which matches if there is a wall in the corresponding direction
      - `Anything`, which matches regardless of what's lies in the corresponding direction

#### Resulting moves
The following values are valid resulting moves:
  - `North`: take one step to the north
  - `East`: take one step to the east
  - `West`: take one step to the west
  - `South`: take one step to the south
  - `StayHere`: don't move

## Write 

## Resources

## Next steps
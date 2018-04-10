## Overview

In this part of the assignment, you'll remove a bit of Scala's host flavor, using tricks
we've learned for implementing internal DSLs.

## Design

When you're done, the user should be able to write the following program, to
solve the empty-room map:
```scala
package pioneer

import picobot.library._
import picobot.library.displays._

import picobot.api.Robot
import picobot.internal.NaturalLanguage

object InternalEmpty extends PicobotGUIApp with NaturalLanguage {
  map = Map(resource("/empty.txt"))

  val robot = new Robot

  0 sweep West
  1 sweep North
  2 sweep South
  3 step East
  4 sweep North
  5 step East
  6 goto 2

  rules = robot.rules

  run()
}
```

**Add this program and its contents to the `pioneer` package, in a file 
called `InternalEmpty.scala`.** Be sure to add and commit it to your 
repository.

Notice that the program now extends `NaturalLanguage`, a trait whose
implementation will be provided by you.

## Implementation

In the file `src > main > scala > internal > NaturalLanguage.scala`, you'll see
the beginnings of an implementation. The file contains the declaration of a 
trait called `NaturalLanguage`. 

The trait declares a field called `robot`, of type `Robot`. This declaration
requires any object that extends `NaturalLanguage` to provide a value for 
`robot`. Above, the `InternalEmpty` object provides a value by creating a new
`Robot` object, just like the API program in the previous part of the 
assignment. 

Your job is to add code to the `NaturalLanguage` trait to somehow make it 
possible for the user to write rules such as this:
```scala
0 sweep West
```

There's not much code to write, but it might take some thought to come up with
the code. Here are some hints, in case you get stuck:
   - [[Hint 1 | Hint1]]
   - [[Hint 2 | Hint2]]
   - [[Hint 3 | Hint3]]
   - [[Hint 4 | Hint4]]
   - [[Hint 5 | Hint5]]

## Next steps

You've finished with this part of the assignment. Remember to 
[[submit a pull request and peer-review and answer discussion questions | Peer-review-and-discussion-questions]].

## Overview

In this part of the assignment, you'll implement a fluent 
application-programming interface (API) that gives users an easier way to write
Picobot rules.

## Design of the API

When you're done, the user should be able to write the following program, to
solve the empty-room map:
```scala
package pioneer

import picolib._
import picolib.displays._

import picobot.api.Robot

object APIEmpty extends PicobotGUIApp {
  map = Map(resource("/empty.txt"))

  val robot = new Robot

  robot.sweep(West)  // state 0
       .sweep(North) // state 1
       .sweep(South) // state 2
       .step(East)   // state 3
       .sweep(North) // state 4
       .step(East)   // state 5
       .goto(2)      // state 6

  rules = robot.rules

  run()
}
```

**Add this program and its contents to the `pioneer` package, in a file 
called `APIEmpty.scala`.** Be sure to add and commit it to your 
repository.

A few things to notice about this program:
   - The program uses chaining, which is provided by the `Robot` class.
   - The `Robot` class has three methods:
      - `step(<direction>)`: corresponds to a rule that says, "When 
        `<direction>` is open, move one step in that direction"
      - `sweep(<direction>)`: corresponds to a pair of rules:
        1. "As long as `<direction>` is open, move in that direction."
        1. "When `<direction>` becomes blocked, stop moving in that direction."
      - `goto(<state>)`: corresponds to a rule that says, "Transition to 
        `<state>`, without moving."
   - The `Robot` class has a `rules` field.

## Implementing the API

You'll be largely on your own to implement the API. Here are some guidelines
that may help you:

You'll want to implement the `Robot` class, with at least three methods: 
`step`, `sweep`, and `goto`. The `step` and `sweep` methods take arguments of 
type `picolib.MoveDirection`. The `goto` method take an `Int` that is a 
rule number.

Additionally, a `Robot` should have a field called `rules`, which holds all the
`Picobot` rules created through calls to `step`, `sweep`, and `goto`.
The easiest way to do this is to declare `rules` to be a `var` of type
`List[Rule]`. The `Robot` methods can then assign new values to the variable.
The provided code already declares this field for you.

A big difference between the library and the API is that the user doesn't 
provide state numbers. Your `Robot` class will need to provide the state
numbers on behalf of the user. How you do so is up to you. I recommend that you
begin by writing out on paper the `picolib` rules that correspond to each 
`Robot` method call (`step`, `sweep`, and `goto`). Then, use that information
to figure out how `Robot` can keep track of states appropriately. Done right,
the user can expect that each method call corresponds to one new state.

## Resources

For writing classes:
   - https://docs.scala-lang.org/tour/classes.html

For working with case classes:
   - https://docs.scala-lang.org/tour/pattern-matching.html#matching-on-case-classes

For working with lists:
   - The official [Scala documentation](https://www.scala-lang.org/api/2.12.5/scala/collection/immutable/List.html)

Remember also that you can (and should!) ask questions on Schoology!

## Next steps

In the next part of the assignment, you'll build on your API to 
[[make Picobot more of an internal DSL|Remove-the-host-flavor,-to-create-an-internal-DSL]].

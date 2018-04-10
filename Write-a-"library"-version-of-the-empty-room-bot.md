## Overview

In this part of the assignment, you'll use an existing Scala library to write a Picobot program that can solve the empty-room map. The goals of this part of the assignment are:
   - As a language-implementer, familiarize yourself with the Picobot library, which you'll use to implement an internal DSL.
   - As a language-user, experience some of the pain of using the library to write a program (and so motivate the need for a better way to write programs 😄).

## Read about the Picobot Scala library

Read [[this page|Picobot-library]] about the provided library for Picobot. You'll need this information to write your first Scala Picobot program.

As you read, you might want to have open the file `src > main > scala > pioneer > LibraryEmpty`, to see an example of a Scala Picobot program.

## Write an empty-room program

Modify the file `src > main > scala > pioneer > LibraryEmpty` and add rules that describe how to navigate the empty-room map. You should need to modify only the list of rules. Be sure to place the rules inside the call to `List`, separated with commas, like so:

```
rules = 
  List( 
    Rule(…),
    Rule(…),
    …
  )
```

It should be relatively straightforward (although a little tedious) to translate your empty-room program from original Picobot notation to the Scala library.

## Next steps

Now it's time to put your language-implementer hat on and 
[[make it easier for people to write Picobot programs|Add-fluency-to-the-library,-using-chaining]].
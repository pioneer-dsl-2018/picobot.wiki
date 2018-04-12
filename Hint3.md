An implicit class might help—one that converts from `Int`s to something that has
a `step`, `sweep`, and a `goto` method.

There are also **implicit definitions**: functions that covert from one type to another, like so:

```scala
implicit def intToString(n: Int): String = n.toString
```
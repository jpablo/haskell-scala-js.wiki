# Functions
## Haskell
```haskell
g :: Int -> Int -> Int -> Int
g x y z = x + y + z
```
### Currying
All functions hare curried in haskell
```haskell
h :: Int -> Int
h = g 2 3
```
## Scala
method
```scala
object myModule {
    def g(x: Int, y: Int, z: Int) = x + y + z
}
```
function
```scala
val f = (x: Int, z: Int, z: Int) => x + y + z
```
methods are not values, just object attributes: pros: can have type parameters

functions are values, so they can't have type parameters. pros: they can be passed around and have several useful methods, as `curried`

explicit η-expansion transforms a method into a function:
```scala
g _
```
```sbt
scala> :t g _
(Int, Int, Int) => Int
```
functions can be curried
```scala
scala> g _ curried
res4: Int => (Int => (Int => Int)) = <function1>
scala> (g _ curried)(1)
Int => (Int => Int) = <function1>
scala> (g _ curried)(1)(2)
Int => Int = <function1>
scala> (g _ curried)(1)(2)(3)
Int = 6
```

### High order functions
Both haskell and scala support passing around and returning functions


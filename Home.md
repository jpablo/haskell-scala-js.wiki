# Functions
## Haskell
```haskell
g :: Int -> Int -> Int -> Int
g x y z = x + y + z
```
Currying
```haskell
h :: Int -> Int
h = g 2 3
```
## Scala
method
```scala
def g(x: Int, y: Int, z: Int) = x + y + z
```
function
```scala
val f = (x: Int, z: Int, z: Int) => x + y + z
```
explicit η-expansion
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

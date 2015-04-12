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
val gf = g _
```
```sbt
:t gf
(Int, Int, Int) => Int
```
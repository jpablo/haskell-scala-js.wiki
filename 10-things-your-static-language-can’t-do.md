# 10 things your static language can’t do
## Challenge accepted!

This blog entry 
http://melix.github.io/blog/2014/12/10-things-static-cant-do.html
claims to show 10 things static languages can't do.

In reality the article mostly compares Java vs Groovy, but nevertheless seems like a fun challenge.

Let's see how far we can go with Scala + a little bit of shapeless.

### 10. OOP done right.
I'll skip this one as not relevant to the current discussion.

### 9. Multimethods
It is claimed that given the following code, groovy will print `1, 2, 3`, as opposed to java which prints `3, 3, 3`
```java
public static int foo(String o) { return 1; }
public static int foo(Date o) { return 2; }
public static int foo(Object o) { return 3; }

public static void main(String[] args) {
    Object[] array = new Object[] { "a string", new Date(), 666 };
    for (Object o : array) {
        System.out.println(foo(o));
    }
}
```
I'll reformulate this challenge as:
> Create a list of elements of different types, 
> and then using a for loop iterate over the elements, 
> apply an arbitrary function and print the result

First let's define a polymorphic function object using shapeless `Poly1`

```scala
import shapeless._

object foo extends Poly1 {
  implicit def caseString    = at[String](o ⇒ 1)
  implicit def caseDate      = at[Date](o ⇒ 2)
  implicit def caseObject[T] = at[T](o ⇒ 3)
}

  foo("a")      == 1
  foo(new Date) == 2
  foo(new {})   == 3
```
Now let's put some values in a HList (to preserve type information):
```scala
val array = "a string" :: new Date :: 666 :: HNil
```
now we can map the list values using four little polymorphic function:
```scala
scala> array.map(foo).toList.foreach(println)
1
2
3
```

### 8. Duck typing
Groovy example:
```groovy
class Duck {
   String getName() { 'Duck' }
}
class Cat {
   String getName() { 'Cat' }
}

def list = [cat, duck]
list.each { obj ->
   println obj.getName()
}
```
will print "Cat Duck"


There are several ways to solve that problem in Scala.

Let's define the classes first:

``` scala
class Duck { def getName = "Duck" }
class Cat  { def getName = "Cat" }
```


#### Structural typing

```scala
// we'll use reflective calls!
import scala.language.reflectiveCalls

// using structural typing
type hasGetName = { def getName: String }

```

this define a type alias for things that have a `getName: String` method.

The first approach is using run time casting:
```scala
List(new Cat, new Duck) foreach { obj ⇒ 
  println(obj.asInstanceOf[hasGetName].getName) 
}
```

Here `List(new Cat, new Duck)` has the type `List[Any]` (due to Scala's type unification). So in order to being able
to call the method getName we need to cast it to the proper type.

A better approach is this:
```scala
List[hasGetName](new Cat, new Duck) foreach { obj ⇒ println(obj.getName) }
```
No need to manually cast, as we are saying upfront that the list will only have `hasGetName` elements.


#### Type Classes
Another approach is use Type Classes

First let's define a trait that defines the method getName. This is the type class
```scala
trait HasName[T] { 
  def getName(t: T): String 
}
```

Now let's define a few instances:
```scala
implicit val duckHasName = new HasName[Duck] { def getName(t: Duck) = t.getName }
implicit val catHasName =  new HasName[Cat]  { def getName(t: Cat) = t.getName }
implicit val hasGetName =  new HasName[hasGetName]  { def getName(t: hasGetName)  = t.getName }
```


Now a generic function that works with HasName instances

```scala
def printName[T](v: T)(implicit ev: HasName[T]) = println(ev.getName(v))
```
```scala
scala>printName(new Cat)
Cat
scala>printName(new Duck)
Duck
scala>printName(new { def getName = "anonymous" })
anonymous
```

finally we need a `Poly1` to been able to map printName onto the HList  

```scala
object bar extends Poly1 { implicit def hasName[T: HasName] = at[T](printName(_)) }

scala> (new Cat :: new Duck :: HNil) map bar
Cat
Duck
```

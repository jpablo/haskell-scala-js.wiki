# 10 things your static language can’t do
## Challenge accepted!

Cédric Champeau wrote an interesting blog entry 
http://melix.github.io/blog/2014/12/10-things-static-cant-do.html.

The article claims to show 10 things static languages can't do.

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
> and then using a for loop to iterate over the elements, 
> apply an arbitrary function and print the result

First let's define a polymorphic function object using shapeless `Poly1`

```scala
import shapeless._

object foo extends Poly1 {
  implicit def caseString    = at[String](o ⇒ 1)
  implicit def caseDate      = at[Date](o ⇒ 2)
  implicit def caseObject[T] = at[T](o ⇒ 3)
}

scala> foo("a")
Int = 1
scala> foo(new Date)
Int = 2
scala> foo(new {})
Int = 3
```
Now let's put some values in a HList (to preserve type information):
```scala
val array = "a string" :: new Date :: 666 :: HNil
```
we can map the list values using our little polymorphic function:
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

First let's define a trait with the required method `getName`. This is the type class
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

To make it a bit clearer let's create a standalone generic function that works with HasName instances

```scala
def printName[T](v: T)(implicit ev: HasName[T]) = println(ev.getName(v))
```
```scala
scala> printName(new Cat)
Cat
scala> printName(new Duck)
Duck
scala> printName(new { def getName = "anonymous" })
anonymous
```

finally we need a `Poly1` to be able to map over the HList. We'll reuse our `printName` function.  

```scala
object bar extends Poly1 { 
  implicit def hasName[T: HasName] = at[T](printName(_)) 
}

scala> (new Cat :: new Duck :: HNil) map bar
Cat
Duck
```

### 7. Respond to non-existing methods
In Groovy land that is done by generating a new method at runtime. 

Not sure something like that can be done with Scala, although there are several alternatives that might or might not
be enough depending on the exact use case. The next few items are related to this.

### 6. Mocking and monkey-patching
 
In Groovy (and most dynamic languages) one can add, remove or modify methods at runtime.
 
In scala adding methods is extremely simple:
 
```scala
implicit class DuckOps(d: Duck) { def quack = "quack!!" }
val d = new Duck
d.quack == "quack!!"
```
The method `quack` was not added to `Duck` but for the programmers perspective it looks very similar.

Now, removing and overriding is a different issue. Not sure it can be done at all. (maybe with macros?)

### 5. Dynamic objects

Here the article refers to the `Expando` object:
```groovy
def p = new Expando()
p.name = 'Cédric'
p.sayHello = { println "Hello $name" }
p.sayHello()
```

Scala has a `Dynamic` trait that can be used to achieve similar functionality (only attributes shown here):
``` scala
class A extends Dynamic {
  private val map = new mutable.HashMap[String, Any]
  def selectDynamic(name: String): Any = { map(name) }
  def updateDynamic(name:String)(value: Any) = { map(name) = value }
}

val a = new A
a.x = 1
```

One problem with this simple implementation is that `a.x` has type `Any` and not `Int`. 

I guess this could be fixed by capturing the runtime type on `updateDynamic`, and having a mapping between names 
and (type, value) so that we can cast it back to the proper type on `selectDynamic`.

### 4. Scripting
Scala (and many static languages) can be scripted.

### 3. Runtime coercion
This is similar to #6, and can be solved using implicit conversions again.
Given types `A` and `B`, an implicit conversion from `A` to `B` 
is a function `implicit def a2b(a: A): B = ...`

### 2. Dynamic binding
This is a little bit unclear to me, so I won't comment anything.

### 1. Mixed mode compilation
I don't think Scala can do something like this. On the other hand, this doesn't look like a dynamic language 
feature to me, but rather a (powerful) Groovy characteristic

What do you think about when you write code?  Are you thinking, "First I'm going to make this whiz, then make it bang!"  Or are you thinking, "Well, to make a whiz, I first need a Whiz class, which then needs a private constructor, a public static factory method, and then some fields to hold the whiz state, followed by some accessor methods...  Wait, why was I defining Whiz?"

Unless a project is incredibly well defined, or something I've done before, I need to try some things out as I code.  Both the data structures and the functions change during this process.  Often I show some prototypes to the business and together we change our goals for the project.  Rigid data definitions are not helpful at this point.

# OOP
I love Types because they
* are compiler-verified documentation of function parameter types
* give good names to data structures
* make refactoring practical with large code bases (and easier with small ones)
* check parameter and return types more easily/effectively than writing tests.

But the discipline of Object Oriented Programming sometimes puts the cart before the horse.  Especially in Java, you generally have to make your classes before writing any functions.  When I finally get around to writing those functions, the classes usually have to change.  I've started to consider defining classes as pre-work that must be done before I can start making code that does anything useful.

What if you could define your functions first, make your project whiz and bang, then easily add good names for your data types?  Dynamic languages all work that way, but most never let you name your data types.  OOP has this process reversed.

I want to start by making something useful, experimenting on my own and with the business.  Only when it works, am I ready to formalize the structures I used.  I also want all the data to be immutable by default.  Oh, and I use Java at my day job.

# Clojure
I started writing Java professionally in 1999 and was Sun Certified in 2002.  In February 2014 I presented a comparison of refactoring in Java, Scala, and Clojure at DevNexus.  When I started working on that talk, I was a particular fan of Scala.  But as the talk progressed, I realized two things about Clojure:

* Immutability prevents at least as many errors as type safety
* Formalizing (defining/naming) data structures before you write the code that uses them is a huge distraction.

I've since added a third:

* Functional Programming focuses you on choosing the right collections and avoids the distractions of looping.

# Loops vs. Functional Transformations

When I write a loop in Java, I start by thinking about termination and off-by-one errors.  I often put `continue` statements at the top of a loop instead of indenting the entire loop body with `if` statements.  `return` statements halt processing and exit the method/function.  `break` statements exit the loop but stay in the function.  At the end of all that, I'm once again left wondering why I was writing a loop in the first place.

When I write a functional transformation, all those concerns disappear.  Instead of thinking, “Oh, I need to process that stuff, I'll add an inner loop!” I'm thinking “What data structure would have the best performance characteristics for that transformation?”  And really, that's the point of this entire article.  I can only think about a limited number of things at once.  Each unnecessary concern takes precious thought power away from a more important one.

# UncleJim

Enter [UncleJim](https://github.com/GlenKPeterson/UncleJim).  An API that enables an easier, safer style of Java programming by leveraging the immutability of Clojure inside the type-safe world of Java.  It takes advantages of Java's type inferencing by avoiding void return types, arrays, primatives, and checked exceptions in lambdas. It can decrease the amount of code you need to write by a factor of at 2x-3x while focusing you on using the right collections for the fastest possible code.

It's a Java 8 API, not a separate language like Clojure or Scala.  The jar file is only about 200K and it compiles and runs great under profile compact1.  It is available under a combined Apache 2.0 and Eclipse license due to the persistent collections being derivative works of the Clojure source code which is licensed under Eclipse.

## Ad Hoc Data Definition

By staticly importing UncleJim's StaticImports.*, you gain access to a number of simple methods for defining immutable data.  For instance, `vec()` creates a vector (which extends List).

`tup()` creates a type-safe heterogeneous map.  OK, that's a mouthful.  You can use `tup()` instead of defining classes.  It actually returns a Tuple class of the appropriate number of generic arguments.  The Java compiler (and most IDEs) can infer the types of the arguments to `tup()`.  If you like, you can later extend UncleJim's tuples to make immutable classes of your own with fewer lines of code.  See this [example](https://github.com/GlenKPeterson/UncleJim/blob/master/src/test/java/org/organicdesign/fp/UsageExampleTest.java#L79).

Less common collection builders are `set()`, `map()`, `sortedSet()`, `sortedMap()`, etc. they pretty much do what you'd expect them to.

You're probably thinking, "Why should I care when Java has built in `Collections.unmodifiableList(Arrays.asList())` and `Collections.singletonList()?`"  Hey, if you want to keyboard all of that in, then read it all back later, I'm not going to argue with you.  But consider:

* UncleJim uses immutable collections, so that when you have a vector of 1000 integers and you call `myVec.append(1001)`, it reuses most if the internal structure of the collection, only ever copying a maximum of 32 items to the new collection.  Adding an item to an unmodifiable list requires copying the entire list.

* UncleJim also has unmodifiable collection wrappers, but unlike `Collections.unmodifiable___()` they deprecate the mutator methods so your IDE and compiler will warn you if you call them by accident.  [Jim's Immutable interfaces extend the Unmodifiable ones](https://github.com/GlenKPeterson/UncleJim/blob/master/inheritanceHierarchy.pdf) so they share this trait.

* Why would you ever want to think about whether you're using `Collections.singletonList()` or `Arrays.asList()` and then remember to pass that to `Collections.unmodifiableList()`?  Call `vec()` instead.  It just does the right thing.

## Transformations

Transformations are like Java 8 streams, but instead of 43 different functional interfaces, Jim has only 3 generic ones.  `Function0` takes zero arguments, `Function1` takes one, and `Function2` takes 2.  Easy, right?  Instead of IntConsumer, use the type system to declare `Function1<Integer,?>`.

Those 43 `java.util.function` interfaces have 11 different names for `apply()`.  UncleJim's Functions have just 2: `applyEx()` throws an exception, while `apply()` wraps that exception.  You still use the same lambda syntax with UncleJim that you would with Java 8 Streams, but without worrying about checked exceptions.

Clojure is perhaps one of the easiest languages to learn functional programming in.  That said, I found the sheer number of higher order functions overwhelming at first.  I kept asking people, “Which are the critical ones, and which are just convenience wrappers?”  For this reason, UncleJim has a limited selection of higher-order functions on its [Transformable](https://github.com/GlenKPeterson/UncleJim/blob/master/src/main/java/org/organicdesign/fp/xform/Transformable.java#L42) interface which work on all collections and xform()'s.  They have been chosen as the most fundamental/useful, yet brief and easy to understand subset of all the possible functional transformations:

```java
// Return only the first numItems.
Transformable<T> take(long numItems);

// Return items from the beginning until the given predicate returns false.
Transformable<T> takeWhile(Function1<? super T,Boolean> predicate);

// Ignore the first numItems and return only those that come after.
Transformable<T> drop(long numItems);

// Add items to the end of this Transformable
Transformable<T> concat(Iterable<? extends T> list);

// Add items to the beginning of this Transformable
Transformable<T> precat(Iterable<? extends T> list);

// Return only the items for which the given predicate returns true.
Transformable<T> filter(Function1<? super T,Boolean> predicate);

// Transform each item into exactly one new item using the given function.
<U> Transformable<U> map(Function1<? super T,? extends U> func);

// Transform each item into zero or more new items using the given function.
<U> Transformable<U> flatMap(Function1<? super T,Iterable<U>> f);

// Eagerly apply the function to each item, accumulating the result in u.
<U> U foldLeft(U u, Function2<U,? super T,U> fun);

// Same as foldLeft, but lets you break on an output condition
<U> U foldLeft(U u, Function2<U,? super T,U> fun,
               Function1<? super U,Boolean> terminateWhen);
```

These transformations are lazy, they don't produce intermediate collections, and they can be immutably chained together.  Better yet, declaring an empty `xform()` on a collection is only 2% slower than a native forEach loop (measured with 30 million Integers), so the performance hit is minimal.  Why would I accept any performance hit at all?  Because it allows me to focus on picking collections that have the performance characteristics most appropriate for the data transformation I am performing.  The 2% performance decrease often becomes totally eclipsed by a performance gain from O(n) to O(log n) or similar.  This isn't about writing slower code.  It's about writing faster, safer code on the first pass.  See the [Transformable usage example](https://github.com/GlenKPeterson/UncleJim/blob/master/src/test/java/org/organicdesign/fp/UsageExampleTest.java#L229).

**Tip:** If you are passed an existing mutable collection, it's most efficient to wrap it in `xform()` (from StaticImports).  This treats the collection as a data source for a functional transformation.

## Production Ready

UncleJim is currently (Oct 2015) in public beta, but we've been using it in production at work since early 2015.  Codecov.io reports [![Code Coverage](http://codecov.io/github/GlenKPeterson/UncleJim/coverage.svg?branch=master)](http://codecov.io/github/GlenKPeterson/UncleJim?branch=master) test coverage, but IntelliJ IDEA reports higher:

![IntelliJ IDEA test coverage](https://github.com/GlenKPeterson/UncleJim/blob/master/testCoverage.png)

Jim is unlikely to have major API changes.  It's called public beta because it's in a burn-in period to prove its reliability and flexibility before being stamped version 1.0.

Any feedback or contributions would be appreciated.
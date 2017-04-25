* When you process data with a Java8 stream, you end up with a mutable collection.
You can choose to do that with Paguro, but it's safer to store your result in an immutable collection.
java.util.Collections can wrap mutable collections in an unmodifiable wrapper, but Paguro's wrappers also deprecate the mutator methods so that your IDE and compiler warn you if you try to call them.

* If you later add or remove a few items, Unmodifiable collections require an expensive defensive copy of the entire collection.
The Clojure-derived collections in Paguro only duplicate the tiny area of the collection that was changed
to return a new immutable collection that shares as much data as practical with the old one.
As immutable collections go, they have excellent performance.

* The [java.util.function interfaces](https://github.com/GlenKPeterson/Paguro/tree/master/src/test/java/org/organicdesign/fp/TradJavaStreamComparisonTest.java#L258) do nothing to help you with Exceptions.
 [Paguro wraps checked exceptions in unchecked ones](https://github.com/GlenKPeterson/Paguro/blob/master/src/main/java/org/organicdesign/fp/function/Function3.java#L25) for you, so that you can write anonymous functions without worrying about exceptions (as you would in Kotlin, Scala, or Clojure).

* For up to 2-argument functions, java.util.function has 43 different interfaces.
The functional methods on these interfaces are named differently, with a total of 11 different names for `apply()`.
Paguro has 3 equivalent interfaces, named by number of arguments (like Scala).
All have an `applyEx()` that you override and an `apply()` method that callers can use if they want to ignore checked exceptions (they usually do).
If you don't want to return a result, declare the return type as `?` and return `null`.
For example: `Function1<Integer,?>` takes an Integer and the return value is ignored.

* You can't use `Collector` on Java 8 streams with immutable data structures.  Even if you love mutability, Java 8 still has the complexity of accumulator vs. combiner functions and a host of implementations of these.  Paguro collects to immutable data structures with simple methods like toImList() or toImSet().  Some collection methods require that you pass a comparator and or map items to key/value pairs, but these are still very simple operations.

* I had an enum, `MyEnum` and wanted to pass `MyEnum::values` as a function reference to a Java 8 stream.  The return-type of `MyEnum.values()` is  `Enum<MyEnum>[]`.  An array of a parameterized type.  Between the `Arrays.asList()`, the cast from `MyEnum[]` to `Enum<MyEnum>[]`, the checked exception in the method body - what a nightmare!  In Paguro, all you need is `vec(MyEnum.values())` and you're in happy functional world.

* If you want to define data in Java 8, you end up learning the difference between Arrays.asList() and Collections.singletonList(), or defining one-off classes for every kind of data you might need before you start writing any code. Paguro has a tiny data-definition language (like a type-safe JSON) with extensible Tuples to give your data structures meaningful type-safe names with a minimum of code.  With Paguro, you can define your data first (using tuples) and name it later.  Even the initial anonymous definition is checked by the type system.
 
* You can still use non-destructive Java 8 stream methods on immutable (or unmodifiable) collections if you want to.  Paguro doesn't affect what you do with mutable collections at all.
#Transforming Existing Collections

The most efficient way to transform existing collections is to wrap them with
```java
xform(someCollection)
```

This makes a lightweight transformation builder using the original mutable collection as a data source.  There are no extra layers to slow things down.

#Don't use Iterators

Use Itera***bles*** to your heart's content, but avoid using Itera***tors*** (and ListIterators) directly unless you are developing your own collections or transformation API.  Itera*tors* are single-shot, mutable, and not at all concurrency friendly.  UncleJim has to support Iterators for backward compatibility with existing Java collections, so there was no way to get rid of them.  UncleJim relies on them internally for speed.

UncleJim tried two alternatives.  One was based on the Clojure idea of a sequence: immutable, lazy, and cached.  The signature looked something like this:

```java
interface Sequence1<T> {
    Option<T> first();
    Sequence1<T> rest();
}
```

Unfortunately, at 30 Million items it was at least 30x slower than using Iterators.  Another attempt was a single-shot, but still thread-safe, sequence that wraps each item in an Option.  You would check whether that Option is None to see if you've passed the last element or not.  This attempt was only about 3x slower than native iterators.

```java
interface Sequence2<T> {
    Option<T> next();
}
```

Ultimately, Transformable took the place of a sequence abstraction in UncleJim.  It's safe, easy to use, and about 98% as fast as native Java iteration.  If you really need to pretend you have a Sequence1, Transformable has `take(1)` and `drop(1)` that you can use like `first()` and `rest()` in a pinch.  That said, everything you could do with Sequence1 you can do faster and just as clearly with Transformable.  Presumably, this is why Clojure now has Transducers.

To recap, Itera***bles*** are immutable and are safe to share, even across threads.  But Itera***tors*** should be treated like nuclear waste and not handled directly when they can be avoided.  Everything in UncleJim implements Itera*ble*, but don't be tempted to touch an Itera*tor*!

#Variable used in lambda expression should be effectively final

In general, UncleJim lets you transform data without exposing any mutation or side effects.  But sometimes you need to mutate in place.  In those rare occasions, you may be tempted to try something like the following illegal attempt to update the counter variable inside a lambda:
```java
int counter = 0;
Function1<Integer,String> f = i -> {
    // ERROR: Variable used in lambda expression should be effectively final
    counter++;
    return ordinal(i);
});
```

The best work-around for this Java 8 limitation is to use java.util.concurrent.atomic.AtomicXxxxx:

```java
final AtomicInteger counter = new AtomicInteger(0);
Function1<Integer,String> f = i -> {
    counter.getAndIncrement();
    return ordinal(i);
});

counter.get(); // 0

f.apply(3);    // "3rd"
counter.get(); // 1

f.apply(2);    // "2nd"
counter.get(); // 2

f.apply(1);    // "1st"
counter.get(); // 3
```

UncleJim used to have a MutableInteger and MutableReference, but they were not thread safe.  AtomicInteger and AtomicReference are thread-safe, performant, and very well designed.  Use them when you come across this limitation.

The above code example was taken from [Function1Test.testMemoize()](https://github.com/GlenKPeterson/UncleJim/blob/master/src/test/java/org/organicdesign/fp/function/Function1Test.java#L266) where we needed to count how many times a function was called to prove that it was being memoized.
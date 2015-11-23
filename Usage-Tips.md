#Existing Collections

The most efficient way to transform existing collections is to wrap them with
```java
xform(someCollection)
```

This makes a lightweight transformation builder using the original mutable collection as a data source.  There are no extra layers to slow things down.

#Variable used in lamba expression should be effectively final

Use java.util.concurrent.atomic.AtomicXxx.  For instance:

```java
// ILLEGAL: Variable used in lamba expression should be effectively final
// int counter = 0;
// Function1<Integer,String> f = i -> {
//     counter++;
//     return ordinal(i);
// });

// Ideal replacement:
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

UncleJim used to have a MutableInteger and MutableReference, but they were not thread safe.  AtomicInteger and AtomicReference are thread-safe, performant, and very well designed.  Use them.

#Don't use Iterators

Use Itera*bles* to your heart's content, but avoid using Itera*tors* (and ListIterators) directly unless you are developing your own collections or transformation API.  Itera*tors* are single-shot, mutable, and not at all concurrency friendly.  Why are they the lowest common denominator of UncleJim?  In a word: speed, but also UncleJim had to support Itera*tors* for backward compatibility with existing Java collections, so there was no way to get rid of them.  Might as well take advantage of their speed since they have to hang around.

UncleJim tried two alternatives.  One was based on the Clojure idea of a sequence: immutable, lazy, and cached.  The signature looked something like this:

```java
interface Sequence1<T> {
    Option<T> first();
    Sequence1<T> rest();
}
```

Unfortunately, it was at least 10x slower than using iterators.  Another attempt was to make a single-shot, but still thread-safe, sequence that wraps each item in an Option.  You would check whether that Option is None to see if you've passed the last element or not.  This attempt was only about 3x slower than native iterators.

```java
interface Sequence2<T> {
    Option<T> next();
}
```

Ultimately, Transformable took the place of a sequence abstraction in UncleJim.  It's safe, easy to use, and about 98% as fast as native Java iteration.  If you really need to pretend you have a Sequence1, Transformable has take(1) and drop(1) that you can use like first() and rest() in a pinch.  I thought about making Transformable actually implement Sequence1, but I couldn't find any case where it would be a benefit.  Everything you can do with Sequence1 you can do faster and just as clearly with Transformable.  Learn how to use it.

To recap, Itera*bles* are immutable and you can be loose and free with how you use them.  But Itera*tors* should be treated like nuclear waste and not handled directly when they can be avoided.  Everything in UncleJim implements Itera*ble*.  Don't be tempted to touch an Itera*tor*!
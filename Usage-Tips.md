DISCLAIMER: Always use source control and have a clean build with all changes committed and pushed before trying anything new.  Good test coverage is also highly recommended.  But you wouldn't be here if you didn't do that already...

#Declare Data

The following declarations require [StaticImports](https://github.com/GlenKPeterson/UncleJim/blob/master/src/main/java/org/organicdesign/fp/StaticImports.java#L36):
```java
static import org.organicdesign.fp.StaticImports.*
```

## Maps
```java
// Obsolete
static final Map<String,String> SHORT_NAME_HASH;
static {
    Map<String,String> m = new HashMap<>();
    m.put(SERVER_NAME_DEMO, "demo");
    m.put(SERVER_NAME_UAT, "uat");
    m.put(SERVER_NAME_INTEGRATION, "integration");
    m.put(SERVER_NAME_DEV, "dev");
    SHORT_NAME_HASH = Collections.unmodifiableMap(m);
}

// Preferred
static final ImMap<String,String> SHORT_NAME_HASH =
        map(tup(SERVER_NAME_DEMO, "demo"),
            tup(SERVER_NAME_UAT, "uat"),
            tup(SERVER_NAME_INTEGRATION, "integration"),
            tup(SERVER_NAME_DEV, "dev"));
```

##Sets
```java
// Obsolete
Set<String> validModes = Collections.unmodifiableSet(
        new HashSet<>(Arrays.asList(MODE_PREADD, MODE_ADD,
                                    MODE_PREUPDATE, MODE_UPDATE)));

// Preferred
ImSet<String> validModes = set(MODE_PREADD, MODE_ADD,
                               MODE_PREUPDATE, MODE_UPDATE);
```

##Lists:
```java
// Obsolete
List<String> timeZones =
        Collections.unmodifiableList(Arrays.asList(
                "Africa/Cairo",
                "Africa/Johannesburg",
                "America/Anchorage"));

// Preferred
ImList<String> timeZones =
        vec("Africa/Cairo",
            "Africa/Johannesburg",
            "America/Anchorage");
```

Each of the above works no matter how big your lists, sets, or maps are.  They work on SortedSet and SortedMap as well.  If you try `sortedSet(...)` on something that doesn't implement Comparable, you'll have to supply a Comparator.

#Eliminate Collections.unmodifiableList() (etc.)

Find places where you use `Collections.unmodifiable...` and replace each with `FunctionUtils.unmod...`.  Then replace the appropriate List/Set/Map types of each of these with UnmodList/UnmodSet/UnmodMap.  UncleJim's Unmod wrappers deprecate all mutation methods so if you try to mutate an unmodifiable collection you'll now get a build warning so you can fix those errors.  This also lets you use UncleJim's transforms on any one of these collections without bothering to wrap it with a call to `xform()` (see next point).

#Transforming Existing Collections

The most efficient way to build an UncleJim transform from a mutable Java.util collection is to wrap it with
```java
xform(someCollection)
```

This makes a lightweight transformation builder using the original mutable collection as a data source.  There are no extra layers to slow things down.

#Replace Loops with Transforms

This is a great way to simplify your code and prevent bugs at the same time.  For instance this
```java
Set<Company> activeCompanies = new HashSet<>();
for (User u : unmodUsers) {
    if (!u.isDeleted()) {
        activeCompanies.add(u.getCompany());
    }
}
```
Becomes:
```java
ImSet<Company> activeCompanies = unmodUsers
        .filter(u -> !u.isDeleted())
        .map(u -> u.getCompany())
        .toImSet();
```

#Don't use Iterators

Use Itera***bles*** to your heart's content, but avoid using Itera***tors*** (and ListIterators) directly unless you are developing your own collections or transformation API.  Itera*tors* are single-shot, mutable, and not at all concurrency friendly.  UncleJim has to support Iterators for backward compatibility with existing Java collections, so there was no way to get rid of them.  UncleJim also relies on them internally for speed.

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

In general, UncleJim lets you transform data without exposing any mutation or side effects.  But sometimes you need to mutate in place.  In those rare occasions, you may be tempted to try something like the following:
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

AtomicInteger and AtomicReference are thread-safe, performant, and very well designed.  Use them when you come across this limitation.

The above code example was taken from [Function1Test.testMemoize()](https://github.com/GlenKPeterson/UncleJim/blob/master/src/test/java/org/organicdesign/fp/function/Function1Test.java#L266) where we needed to count how many times a function was called to prove that it was being memoized.
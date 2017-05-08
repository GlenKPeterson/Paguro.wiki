DISCLAIMER: Always use source control and have a clean build with all changes committed and pushed before trying anything new.  Good test coverage is also highly recommended.  But you wouldn't be here if you didn't do that already...

# Declare Data

The following declarations require [StaticImports](https://github.com/GlenKPeterson/Paguro/blob/master/src/main/java/org/organicdesign/fp/StaticImports.java#L36):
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

## Sets
```java
// Obsolete
Set<String> validModes = Collections.unmodifiableSet(
        new HashSet<>(Arrays.asList(MODE_PREADD, MODE_ADD,
                                    MODE_PREUPDATE, MODE_UPDATE)));

// Preferred
ImSet<String> validModes = set(MODE_PREADD, MODE_ADD,
                               MODE_PREUPDATE, MODE_UPDATE);
```

## Lists:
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

# ~~Eliminate Collections.unmodifiable...~~

~~If you aren't ready to convert all your collections to Im-collections, find places where you use:~~
```java
import java.util.Collections;

public List foo() {
   return Collections.unmodifiableList(someList);
}
```
~~and replace each with~~
```java
// On second thought, this isn't' useful.  Either declare
// immutable collections using the abbreviated syntax as above
// or transform them using the xform() function as below.
static import org.organicdesign.fp.FunctionUtils.*

public UnmodList foo() {
   return unmodList(someList);
}
```

~~Paguro's Im... and Unmod... interfaces deprecate all mutation methods so if you try to mutate an immutable/unmodifiable collection you'll get a build warning so you can fix those errors.  This means you can change functions to return Im... or Unmod... collections and know when you compile your program whether it attempts to modify them!~~

~~This also lets you use Paguro's transforms on any one of these collections without bothering to wrap it with a call to `xform()` (see next point).~~

# Transforming Existing Collections

The most efficient way to build a Paguro transform from a mutable Java.util collection is to wrap it with
```java
static import org.organicdesign.fp.StaticImports.*

xform(someCollection)
```

This makes a lightweight transformation builder using the original mutable collection as a data source.  There are no extra layers to slow things down.

#Replace Loops with Transforms

This is a great way to simplify your code and prevent bugs at the same time.  For instance this
```java
Set<Company> activeCompanies = new HashSet<>();
for (User u : someUsers) {
    if (!u.isDeleted()) {
        activeCompanies.add(u.getCompany());
    }
}
```
Becomes:
```java
ImSet<Company> activeCompanies = xform(someUsers)
        .filter(u -> !u.isDeleted())
        .map(u -> u.getCompany())
        .toImSet();
```

# Use Itera*ble*s, Not Itera*tor*s

Itera***bles*** are good because because they are immutable and safe to share, even across threads.  Use them as much as you like.

Itera***tors*** are bad because they are single-shot, mutable, and not at all concurrency friendly.  Don't use them directly unless you are developing your own collections or transformation API.  Paguro has to support Itera***tors*** for compatibility with existing Java collections and relies on them internally for speed.  In short: Paguro uses Itera***tors*** so you don't have to.

## Mnemonics:
 - Itera***ble*** is desira***ble***.  Itera***tor*** is a devasta***tor***.
 - I'm a***ble*** to avoid the ga***tor***.

# Variable used in lambda expression should be effectively final

In general, Paguro lets you transform data without exposing any mutation or side effects.  But sometimes you need to mutate in place.  On those rare occasions, you may be tempted to try something like the following:
```java
int counter = 0;
Function1<Integer,String> f = i -> {
    // ERROR: Variable used in lambda expression should be effectively final
    counter++;
    return ordinal(i);
});

counter; // 0

f.apply(3); // "3rd"
counter;    // 1

f.apply(2); // "2nd"
counter;    // 2

f.apply(1); // "1st"
counter     // 3
```

The best work-around for this Java 8 limitation is to use `java.util.concurrent.atomic.Atomic...`:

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

The above code example was taken from [Function1Test.testMemoize()](https://github.com/GlenKPeterson/Paguro/blob/master/src/test/java/org/organicdesign/fp/function/Function1Test.java#L266) where we needed to count how many times a function was called to prove that it was being memoized.
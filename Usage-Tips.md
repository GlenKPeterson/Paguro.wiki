#Existing Collections

The most efficient way to transform existing collections is to wrap them with `xform(someCollection)`.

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
f.apply(3); // "3rd"
counter.get(); // 1
f.apply(2); // "2nd"
counter.get(); // 2
f.apply(1); // "1st"
counter.get(); // 3
```

I had created a mutable integer and mutable reference, but they were in no way thread safe.  AtomicInteger and AtomicReference are both thread-safe and very well designed.  Use them.
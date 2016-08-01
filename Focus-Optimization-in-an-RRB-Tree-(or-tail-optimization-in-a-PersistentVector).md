The most significant difference between the Mutable and Persistent vector is that the mutable one allocates a 32-element tail and adds items to it without copying anything.  The persistent one allocates a new tail and copies the old into it every time the tail is appended to.  This makes Clojure's MutableVector about 5x faster than its PersistentVector (see this [Performance Test](https://github.com/GlenKPeterson/UncleJim/issues/4#issuecomment-220801534)).

The shallow tree structure that most of the data is stored in has to be identical between mutable and persistent so that you can quickly make a persistent version from a mutable one.  The mutable/builder must not provide a way to accidentally modify the internals of the resulting persistent collection.  So the opportunity for mutable optimization lies almost exclusively in the tail.

In an RRB Tree, the tail is called the "focus" because it optimizes inserts near whatever index the last insert/append was made to - it can move around the data structure.  Random inserts defeat this optimization when the vector becomes large (the focus stores a bigger percentage of a smaller vector).  So allocating a 32-element focus every time would be be unacceptable for random inserts.

But we can reduce allocations and copies in the focus of the RRB-tree *only as that focus grows* using the following algorithm:
- Track the number of focus elements separately from the length of the focus array: numFocusElements
- If there is no focus, the new item becomes the single element of a new focus.
- If an add operation finds the focus array has 32 elements, push the focus into the tree, same as you would for a persistent collection, and the new item becomes the single element of a new focus.
- If an add operation finds the focus array full (with less than 32 elements), allocate a new array of double the length and copy the elements of the old array into the new one.
- If there is an item at numFocusElements, throw a ConcurrentModificationException (see Synchronization below)
- Add the item to the existing focus array and increment numFocusElements

Here we compare:
 - Hickey's PersistentVector tail/focus which allocates a new focus and copies the old one for each append
 - A Hybrid approach which doubles the length of the focus (as explained above)
 - Hickey's MutableVector tail/focus which allocates a 32-length focus once and never copies.

In the following table:
 - **FS** means Focus Size
 - **Tail Impl.**: Persistent: how the tail works in Rich Hickey's PersistentVector.  Hybrid: what this post describes.  Mutable: how the tail works in Rich Hickey's TransientVector.
 - **Alloc** arrays are created big enough for this many cumulative total objects.  This does *not* count allocation of the numFocusElements counter.
 - **Copy** this many cumulative objects are copied from one array to another.  For the Synchronized version (below) there would be one additional object to copy (the object to synchronize on).

| FS | Tail Impl. | Alloc | Copy |
| ---: | -------- | ----: | ---: |
|  1 | Persistent |     1 |    0 |
|  1 | Hybrid     |     1 |    0 |
|  1 | Mutable    |    32 |    0 |
|   |   |   |  |
|  2 | Persistent |     3 |    1 |
|  2 | Hybrid     |     3 |    2 |
|   |   |   |  |
|  3 | Persistent |     6 |    2 |
|  3 | Hybrid     |     7 |    3 |
|   |   |   |  |
|  4 | Persistent |    10 |    6 |
|  4 | Hybrid     |     7 |    3 |
|   |   |   |  |
|  8 | Persistent |    36 |   28 |
|  8 | Hybrid     |    15 |    7 |
|   |   |   |  |
| 16 | Persistent |   136 |  120 |
| 16 | Hybrid     |    31 |   15 |
|   |   |   |  |
| 32 | Persistent |   392 |  376 |
| 32 | Hybrid     |    63 |   31 |
| 32 | Mutable    |    32 |    0 |

Notes: 
Mutable starts out far behind due to the one-time allocation.  PersistentVector starts off slightly ahead of Hybrid because it uses the length built into the array while Hybrid has to store the length separately.  Around 4 to 12 items, Hybrid gains an increasing lead on PersistentVector.  Then Mutable beats Hybrid as we near 32 items, but both do 1/5 the work of the Persistent.

We could use a regular array for the first ~4 elements and switch to the Hybrid approach later.  This requires an extra *if* statement for both building and accessing.  When adding the 5th element, we could take that as some assurance that the inserts are localized and allocate a 32-slot array and treat like the mutable one from then on.

This Hybrid approach would provide near the same gains as the Mutable if inserts are usually localized to fall within the focus.  And it would work nearly as well as the PersistentVector if inserts are totally random and the data structure is large.

TODO: Implement and time.

#Synchronization
I think we can modify the above "Hybrid" algorithm to provide thread-safe apparent immutability in a way that approaches the speed of the Mutable one by making the following changes:

- Synchronize all access to the focus array (maybe by wrapping it in a Focus object that holds the array and numFocusElements - then synchronize on the Focus object).  Note that only access to the focus needs to be synchronized because the tree is immutable.
- If there is an item at numFocusElements, it means that another thread has already appended into to the underlying array.  Make a copy of the focus (up to numFocusElements - 1), exit the synchronized block, and add the element to the new focus.  This is the worst case scenario, which hopefully won't come into play very often.
- Removing an item from the focus or inserting an item at a random place in the focus would have to copy the focus as well.

Really, if you want to share something mutable between threads and you don't have a messaging system, Java's existing concurrent queue or double-ended queue is the preferred data structure.  I don't think we need to replace that.  But I think the above algorithm is at least worth a try.  For pure appends, when you add enough stuff to start pushing the focus regularly into the tree, I don't think there will be that much difference between the amount of work done by the Hybrid focus vs. the Mutable focus.

#Mutable Builder
I think a mutable builder may not have enough performance improvement to be necessary at all.  If you really need mutability in a single thread that badly, just use an ArrayList.  That's what it's designed for and it's fairly unbeatable.
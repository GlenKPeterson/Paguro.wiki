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

Here we compare theoretical number of operations assuming all operations take the same amount of time:
 - Hickey's PersistentVector tail/focus which allocates a new focus and copies the old one for each append
 - A Hybrid approach which doubles the length of the focus (as explained above)
 - Hickey's MutableVector tail/focus which allocates a 32-length focus once and never copies.

| Focus Size | Allocations | Copies | Allocations | Copies | Allocations | Copies |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| | **Persistent** | | **Hybrid** | | **Mutable** | |
| 1 | 1 | 0 | 1 | 0 | 32 | 0 |
| 2 | 2 | 1 | 2 | 1 | 0 | 0 |
| 3 | 3 | 2 | 4 | 2 | 0 | 0 |
| 4 | 4 | 3 | 0 | 0 | 0 | 0 |
| **Cumulative** | **10** | **6** | **7** | **3** | **32** | **0** |
|  |  |  |  |  |  |  |
| 5 | 5 | 4 | 8 | 4 | 0 | 0 |
| 6 | 6 | 5 | 0 | 0 | 0 | 0 |
| 7 | 7 | 6 | 0 | 0 | 0 | 0 |
| 8 | 8 | 7 | 0 | 0 | 0 | 0 |
| **Cumulative** | **36** | **28** | **15** | **7** | **32** | **0** |
|  |  |  |  |  |  |  |
| 9 | 9 | 8 | 16 | 8 | 0 | 0 |
| 10 | 10 | 9 | 0 | 0 | 0 | 0 |
| 11 | 11 | 10 | 0 | 0 | 0 | 0 |
| 12 | 12 | 11 | 0 | 0 | 0 | 0 |
| 13 | 13 | 12 | 0 | 0 | 0 | 0 |
| 14 | 14 | 13 | 0 | 0 | 0 | 0 |
| 15 | 15 | 14 | 0 | 0 | 0 | 0 |
| 16 | 16 | 15 | 0 | 0 | 0 | 0 |
| **Cumulative** | **136** | **120** | **31** | **15** | **32** | **0** |
|  |  |  |  |  |  |  |
| 17 | 17 | 16 | 32 | 16 | 0 | 0 |
| 18 | 18 | 17 | 0 | 0 | 0 | 0 |
| ... | ... | ... | ... | ... | ... | ... |
| **Cumulative** | **392** | **376** | **63** | **31** | **32** | **0** |

**Notes:**
Mutable starts out far behind due to the one-time allocation.  Around 4 to 12 items, Hybrid gains an increasing lead on PersistentVector.  Then Mutable beats Hybrid as we near 32 items, but both do less than 1/5 the cumulative total work of the Persistent.

These numbers ignore the number of internal objects copied/modified for each add - usually there will be a tree pointer, a size, and some approaches have a separate tailSize or possibly a lock object (explained in the next section).  Not knowing the exact number of items or their costs, I'm left them them out of the above.

We could use a regular array for the first ~4 elements and switch to the Hybrid approach later.  This requires an extra *if* statement for both building and accessing.  This Hybrid approach would provide near the same gains as the Mutable if inserts are usually localized to fall within the focus.  And it would work nearly as well as the PersistentVector if inserts are totally random and the data structure is large.

TODO: Implement and time.

#Synchronization
I think we can modify the above "Hybrid" algorithm to provide thread-safe apparent immutability in a way that approaches the speed of the Mutable one by making the following changes:

- Synchronize all access to the focus array (maybe by wrapping it in a Focus object that holds the array and numFocusElements - then synchronize on the Focus object).  Note that only access to the focus needs to be synchronized because the tree is immutable.
- If there is an item at numFocusElements, it means that another thread has already appended into to the underlying array.  Make a copy of the focus (up to numFocusElements - 1), exit the synchronized block, and add the element to the new focus.  This is the worst case scenario, which hopefully won't come into play very often.
- Removing an item from the focus or inserting an item at a random place in the focus would have to copy the focus as well.

Really, if you want to share something mutable between threads and you don't have a messaging system, Java's existing concurrent queue or double-ended queue is the preferred data structure.  I don't think we need to replace that.  But I think the above algorithm is at least worth a try.  For pure appends, when you add enough stuff to start pushing the focus regularly into the tree, I don't think there will be that much difference between the amount of work done by the Hybrid focus vs. the Mutable focus.

#Mutable Builder
I think a mutable builder may not have enough performance improvement to be necessary at all.  If you really need mutability in a single thread that badly, just use an ArrayList.  That's what it's designed for and it's fairly unbeatable.
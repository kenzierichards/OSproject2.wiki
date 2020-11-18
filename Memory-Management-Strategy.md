## First-Fit Memory Management Overview
First-fit memory management allocates the first hole of memory that is large enough to accomodate the process. In our implementation, the search for the first-fit hole will start from the beginning of memory. From there, it will check any available holes against the size of the incoming process. If the hole is larger than the memory requirement, it will place the process there. If not, the search continues until an adequate hole is found.

### Pros
A benefit to first-fit memory management is that it is the fastest search strategy. The search immediately stops at the first hole that can accomodate the new process.

### Cons
First-fit wastes memory. This strategy can allocate small processes to a large hole if the hole is near the top of memory, which can lead to larger processes not having a place to go because a hole that could have accomodated it is full of small processes. This leads to a lot of wasted space and processes having to wait longer than in other memory management strategies.
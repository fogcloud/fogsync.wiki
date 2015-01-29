# Concurrent EFT Operations

Basic Ops:

 * Put
 * Get
 * Del
 * Merge
 * Gc

## Put 

 * Save file to encrypted blocks (write-new).
 * Read root (conflicting).
 * Read tree (read-immutable).
 * Write new tree blocks (write-new).
 * Update the root (conflicting).

## Get

 * Read root (conflicting).
 * Read tree (read-immutable).
 * Read blocks (read-immutable).

## Del

 * Is a put, with no data blocks to save.

## Merge

 * Read root A, read root B (conflicting?)
 * Read tree and blocks (read-immutable)
 * Write merge (write-new).
 * Write root A+B (conflicting?)

## GC

 * Start at a root, get list of active blocks.
 * If root has changed, data will be out of date.

# Many Roots

The merge strategy is currently order-independent. Regardless of merge order, the most recent event for each path will win. This means that everything can be implemented conflict-free by simply allowing every change to produce a new root, and then eliminating excess roots by merging.
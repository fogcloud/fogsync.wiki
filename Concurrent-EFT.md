# Concurrent EFT Operations

Basic Ops:

 * Put
 * Get
 * Del
 * Merge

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

 * 


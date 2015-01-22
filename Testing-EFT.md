EFT, or Encrypted File Tree, is a format for storing a directory tree of data files efficiently and opaquely. It's basically an encrypted filesystem backed by some constant-size files in a directory.

EFT is transactional: Any partially committed change can be rolled back. EFT is persistent: if you have a reference to an older version of the tree, that reference will still be valid and unchanged after updates (until garbage collection occurs).

EFT is currently functional but slow and clunky. In order to clean it up, it needs tests so I can be sure it still basically works.

Operations to test:

 - Put (new, over)
 - Get (incl missing)
 - Del (incl missing)
 - GC

Issues to fix:

 - blocks should have one level of prefix-directories, just to warn people looking around
 - arbitrary concurrent access should be possible, with minimal file-based locks

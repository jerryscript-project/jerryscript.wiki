- Implement long/setjmp based exception handling -> coding without error checking

Example:
  a = get_property(); // Gives back a valid pointer, or never returns (an exception is thrown instead)

Buffer management example:
  // Pushed to the stack
  b1 = pushNewBuffer(1000);
  b2 = pushNewBuffer(1000);
  b3 = pushNewBuffer(1000);
  resizeBuffer(b2, 2000);

  // end: these functions are ALWAYS successful
  pb1 = releaseRawPointer(b1);
  pb2 = releaseRawPointer(b2);
  pb3 = releaseRawPointer(b3);

- All in one: copy all source/header files into one file. Reduces binary size a lot.

- Switch based interpreter (function calls saves registers -> unnecessary)

- Keep a few freed number values for faster number allocation (for math heavy tests)

- Accelerate small integer computations (most JS numbers are small integer numbers)

- Performance: simple code -> less instruction (smaller binary), faster execution
  use simple arrays, less fields

- Reference counting is costly, and frequent operation, but freeing unreferenced objects is rare

- Move UTF8 to CESU8 string representation
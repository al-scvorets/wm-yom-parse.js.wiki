05/24 15, v0.2.0
================
- changed "label" to "text" prop name in output (clarification of terminology?)
- multiline node texts with '\', '+', '-' continuation symbols.
  One can use any of of these symbols just before LF to make multiline node texts
- hash symbol '#' breaks the node and starts the new one. There are 2 cases:

  1) # comments; if there is a space blank after '#' then a subsequent node is entirely ignored.
   It allows to make comments in the source

  2) #\<name\>. The name should start with letter, '\_' or '$' and continues with letter, digit, '\_' or '$'.
   It adds the prop `"hash": {<name>: true}` to a subsequent node.

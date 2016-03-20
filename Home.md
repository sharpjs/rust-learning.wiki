## Toy Language *AEx*

### Lexical Structure

#### Whitespace

Both LF and CR/LF are recognized as a newline.  Unless escaped by a backslash, a newline ends the current statement.

Whitespace consists of space (`0x20`), tab (`0x09`), and backslash-newline (`0x5C`+*newline*).
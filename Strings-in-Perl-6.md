Basic information about strings

1. How are strings stored in P6?

Strings are stored in a Scalar and are enclosed in single or double quotes.
```perl6
my $name = 'John Doe';
my $name2 = "James Doe";

say $name;
say $name2;
```
Output:
```sh
$
John Doe
James Doe
```

2. What are some functions available for strings?

* uc - will uppercase all characters in a string.
* chars - will return the number of characters in string.
* flip - will return the same string in reverse.

```perl6
my $name = 'John Doe';

say $name.uc;
say $name.chars;
say $name.flip;
```

Output:
```sh
$
JOHN DOE
8
eoD nhoJ

```
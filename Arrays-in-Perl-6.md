Basic questions about arrays.

You can define arrays of fixed length, then assign to individual elements.
```perl6
#!/usr/bin/env perl6

my @array[10];
@array[0] = 7;
@array[3] = 'string';
say @array;
```
_Output:_
```sh
$ perl6 array.pl6 
[7 (Any) (Any) string (Any) (Any) (Any) (Any) (Any) (Any)]
```

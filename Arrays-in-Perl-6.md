Basic questions about arrays.

You can define arrays of fixed length, then assign to individual elements.
```perl6
#!/usr/bin/env perl6

my @array[10];
@array[0] = 7;
@array[3] = 'string';
say @array;
```
Output:
```sh
$ perl6 array.pl6 
[7 (Any) (Any) string (Any) (Any) (Any) (Any) (Any) (Any)]
```
Radix notation:  for expressing integers in bases other than base 10:
```perl6
my $ox = :8<63>;
my $hx = :16<a1>;

say $ox;
say $hx;
```
Output:
```sh
51
161
```
```perl6
my $p = 17;
my $q = 18;
say $p.is-prime;
say $q.is-prime;
```
Output:
```sh
True
False
```
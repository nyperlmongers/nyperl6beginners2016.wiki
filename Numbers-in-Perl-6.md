Study questions pertaining to numbers.

1. How are numbers stored in P6?
```perl6
my $integer = 6;
my $rational = 6/5;
my $next = 9/3;
my $pi = 3.1415926;

say $integer;
say $rational;
say $next;
say $pi;
```
Output:
```sh
$ p6 numbers.pl6 
6
1.2
3
3.1415926
```
```perl6
# http://perl6intro.com/#_scalars
say "numerator: ", $rational.numerator;
say "denominator: ", $rational.denominator;
say "nude: ", $rational.nude
```
Output:
```sh
say "numerator: ", $rational.numerator;
say "denominator: ", $rational.denominator;
say "nude: ", $rational.nude
```
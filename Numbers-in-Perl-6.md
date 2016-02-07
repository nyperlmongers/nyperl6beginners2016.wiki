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
say '';
say $integer.WHAT;
say $rational.WHAT;
say $next.WHAT;
say $pi.WHAT;
say '';
say $integer.perl;
say $rational.perl;
say $next.perl;
say $pi.perl;

```
Output:
```sh
$ p6 numbers.pl6 
6
1.2
3
3.1415926

(Int)
(Rat)
(Rat)
(Rat)

6
1.2
3.0
3.1415926
```
```perl6
# http://perl6intro.com/#_scalars
say "numerator: ", $rational.numerator;
say "denominator: ", $rational.denominator;
say "nude: ", $rational.nude
```
"nude" = **nu** + **de** (list of **nu**merator and **de**nominator)

Output:
```sh
numerator: 6
denominator: 5
nude: (6 5)
```
```perl6
my $x = 5_00000;
say q|Type an integer 5_00000; it comes back as: |, $x;
```
Output:
```sh
Type an integer 5_00000; it comes back as: 500000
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
Octals are handled differently from in Perl 5:
```sh
$ perl -E 'say 073'
59
$ perl6 -e 'say 073'
Potential difficulties:
    Leading 0 does not indicate octal in Perl 6.
    Please use 0o73 if you mean that.
    at -e:1
    ------> say 073⏏<EOL>
73
$ perl6 -e 'say 0o73'
59
```
But hexadecimals appear to be similar to Perl 6.
```sh
$ perl -E 'say 0xa1'
161
$ perl6 -e 'say 0xa1'
161
```
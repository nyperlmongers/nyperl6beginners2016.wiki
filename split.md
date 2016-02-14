```perl6
my ($str, @rv);
$str = 'This is a string to be split';
say q|$str:                     |, $str;
say '';
say "split on single-character delimiter found in string:";
@rv = split('t', $str); print "<$_>" for @rv; print "\n";
say '';
say "split on single-character delimiter found in string; method notation:";
@rv = $str.split('t'); print "<$_>" for @rv; print "\n";
say '';
say "split on multiple-character delimiter found in string:";
@rv = split('tr', $str); print "<$_>" for @rv; print "\n";
say '';
say "split on single-character delimiter NOT found in string:";
@rv = split('x', $str); print "<$_>" for @rv; print "\n";
say '';
say "split on empty string:";
@rv = split('', $str); print "<$_>" for @rv; print "\n";
say '';
say "split on single-character delimiter found in string with limit on number of elements returned:";
@rv = split('t', $str, 2); print "<$_>" for @rv; print "\n";
say '';
say "split on any of a list of delimiters found in string; use < > to denote list:";
@rv = split(<t i>, $str); print "<$_>" for @rv; print "\n";
say '';
say "split on any of a list of delimiters found in string; use < > to denote list:";
@rv = split(<is g>, $str); print "<$_>" for @rv; print "\n";
say '';
say "split on a pattern:";
@rv = $str.split(/<[tri]>/); print "<$_>" for @rv; print "\n";
```
_Output:_
```sh
$ perl6 split.pl6
$str:                     This is a string to be split

split on single-character delimiter found in string:
<This is a s><ring ><o be spli><>

split on single-character delimiter found in string; method notation:
<This is a s><ring ><o be spli><>

split on multiple-character delimiter found in string:
<This is a s><ing to be split>

split on single-character delimiter NOT found in string:
<This is a string to be split>

split on empty string:
<><T><h><i><s>< ><i><s>< ><a>< ><s><t><r><i><n><g>< ><t><o>< ><b><e>< ><s><p><l><i><t><>

split on single-character delimiter found in string with limit on number of elements returned:
<This is a s><ring to be split>

split on any of a list of delimiters found in string; use < > to denote list:
<Th><s ><s a s><r><ng ><o be spl><><>

split on any of a list of delimiters found in string; use < > to denote list:
<Th>< >< a strin>< to be split>

split on a pattern:
<Th><s ><s a s><><><ng ><o be spl><><>
```
Note the following difference between Perl 5 and Perl 6.  Take a simple program written the same way in each language.
```perl5
my ($str, @rv);
$str = 'This is a string to be split';
@rv = split(/<[tri]>/, $str);
print "<$_>" for @rv; print "\n";
@rv = split(/[tri]/, $str);
print "<$_>" for @rv; print "\n";
```
Run it first in Perl 5:
```sh
perl split_char_class_delimiter.pl 
<This is a string to be split>
<Th><s ><s a s><><><ng ><o be spl>
```
Now run it in Perl 6:
```sh
$ perl6 split_char_class_delimiter.pl 
<Th><s ><s a s><><><ng ><o be spl><><>
<This is a s><ng to be split>
```
Explanation?

**Optional Named Parameters**

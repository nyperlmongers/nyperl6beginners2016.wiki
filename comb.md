comb() is a function (or method) which, in certain respects, is the mirror-image of split().
```perl6
my ($str, $comb, @rv);
$str = 'This is a string to be split';
say q|$str:                     |, $str;
$comb = 'This is a string to be combed';
say q|$comb:                    |, $comb;
say '';
say "split on multiple-character delimiter -- 'tri' -- found in string:";
say q|split('tri', $str);|;
@rv = split('tri', $str); print "<$_>" for @rv; print "\n";
say '';
say "comb on multiple-character string matcher -- 'tri' -- found in string:";
say q|comb('tri', $str);|;
@rv = comb('tri', $str); print "<$_>" for @rv; print "\n";
say '';
say "comb on multiple-character pattern matcher -- /tri/ -- found in string:";
say q|comb(/tri/, $str);|;
@rv = comb(/tri/, $str); print "<$_>" for @rv; print "\n";
say '';
say "/[tri]/ produces same output as above; why?";
say q|comb(/[tri]/, $str);|;
@rv = comb(/[tri]/, $str); print "<$_>" for @rv; print "\n";
say '';
say "but /<[tri]>/ behaves more like a character class";
say q|comb(/<[tri]>/, $str);|;
@rv = comb(/<[tri]>/, $str); print "<$_>" for @rv; print "\n";
say '';
say "integer '1' as matcher for comb()";
say q|comb(1, $str);|;
@rv = comb(1, $str); print "<$_>" for @rv; print "\n";
say '';
say "integer '7' as matcher for comb()";
say q|comb(7, $str);|;
@rv = comb(7, $str); print "<$_>" for @rv; print "\n";
say '';
say "limit the number of fields returned by comb()";
say q|comb(7, $str, 2);|;
@rv = comb(7, $str, 2); print "<$_>" for @rv; print "\n";
say '';
say "method format";
say q|$str.comb(7, 2);|;
@rv = $str.comb(7, 2); print "<$_>" for @rv; print "\n";
```
_Output:_
```sh
$str:                     This is a string to be split
$comb:                    This is a string to be combed

split on multiple-character delimiter -- 'tri' -- found in string:
split('tri', $str);
<This is a s><ng to be split>

comb on multiple-character string matcher -- 'tri' -- found in string:
comb('tri', $str);
<tri>

comb on multiple-character pattern matcher -- /tri/ -- found in string:
comb(/tri/, $str);
<tri>

/[tri]/ produces same output as above; why?
comb(/[tri]/, $str);
<tri>

but /<[tri]>/ behaves more like a character class
comb(/<[tri]>/, $str);
<i><i><t><r><i><t><i><t>

integer '1' as matcher for comb()
comb(1, $str);
<T><h><i><s>< ><i><s>< ><a>< ><s><t><r><i><n><g>< ><t><o>< ><b><e>< ><s><p><l><i><t>

integer '7' as matcher for comb()
comb(7, $str);
<This is>< a stri><ng to b><e split>

limit the number of fields returned by comb()
comb(7, $str, 2);
<This is>< a stri>

method format
$str.comb(7, 2);
<This is>< a stri>
```
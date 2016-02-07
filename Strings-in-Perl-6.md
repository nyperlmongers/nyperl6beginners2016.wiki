Basic information about strings

1 How are strings stored in P6?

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

2 What are some functions available for strings?


* chars - will return the number of characters in string.
* flip - will return the same string in reverse.
* Case handling
  * uc, lc - will uppercase, lowercase all characters in a string.
  * fc - "fold case" converts all chars to a form suitable for case-less comparisons. [This page discusses case folding's challenges.](https://www.w3.org/International/wiki/Case_folding)
  * tc - "title case" upper-cases the 1st character in a string, leaving the rest.
  * tclc - Uppercase first char, lowercase the rest
  * wordcase - Uppercase each word. Can add rules, see [S32 "Str" notes.](https://faq.perl6.org/S32/Str.html) 
```perl6
my $name = 'John Doe';

say $name.uc;
say $name.chars;
say $name.flip;

say 'Pass-Straße'.fc;

my $mixed_case='abC dEf ghI';
say 'tc=', $mixed_case.tc;
say 'tclc=', $mixed_case.tclc;
say 'wordcase=', $mixed_case.wordcase;
```

Output:
```sh
$
JOHN DOE
8
eoD nhoJ
pass-strasse
tc=AbC dEf ghI
tclc=Abc def ghi
wordcase=Abc Def Ghi

```
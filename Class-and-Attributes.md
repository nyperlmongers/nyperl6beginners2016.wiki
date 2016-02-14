How do you define a class in Perl 6?

```perl6

class BlackMage {

}

```

How do you define scalar attributes for a class ?

```perl6
class BlackMage {
    has $.name;
}

my $player1 = BlackMage.new( name => "MontBlanc");
say $player1.perl;
```
OUTPUT:

```shell
$ BlackMage.new(name => "Montblanc")
```
How do you define a list attribute for a class?

```perl6
class BlackMage{
     has $.name;
     has @.magic;
}

my $player1 = BlackMage.new( name => "Montblanc" , magic => [ "fire", "ice"]);
say $player1.perl;
```

OUTPUT:

```shell
$ BlackMage.new(name => "Montblanc", magic => ["fire", "ice"])
```
How do you assign a default value to an attribute?

```perl6
class BlackMage{
      has $.name = "Vivi Ornitier";
      has @.magic = ["fire","water","thunder"]
}

my $player1 = BlackMage.new( name => "Montblanc" , magic => [ "fire", "ice"]);
my $player2 = BlackMage.new();

say $player1.perl;
say $player2.perl;
```

OUTPUT:

```shell
$
BlackMage.new(name => "Montblanc", magic => ["fire", "ice"])
BlackMage.new(name => "Vivi Ornitier", magic => ["fire", "water", "thunder"])
```
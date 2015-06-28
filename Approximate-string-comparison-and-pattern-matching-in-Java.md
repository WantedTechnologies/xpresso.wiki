With [xpresso](https://github.com/WantedTechnologies/xpresso) you can perform an approximate string comparison and pattern matching in Java using the Python's [FuzzyWuzzy algorithm](https://github.com/seatgeek/fuzzywuzzy).

Approximate string comparison:
```
x.print(x.String("Hello World").similarity("Hello Wold!"))

Console: 91
```
The output is 100% compatible with [FuzzyWuzzy](https://github.com/seatgeek/fuzzywuzzy).

Approximate pattern matching:
```
x.print(x.String("You are cooding in Java.").search("coding"));

Console: 8
```

Get similar strings:
```
list<String> lookAlikes = x.String("apple").lookAlikes(x.list("ape", "apples", "peach", "puppy"),50);

x.print(lookAlikes);

Console: [ape, apples]
```
With [xpresso](https://github.com/WantedTechnologies/xpresso) you can transliterate any unicode string.

```
String trans = x.String("Чичётка 北亰").translit();

x.print(trans);

Console: Čičëtka bei jing

x.print(trans.stripAccents());

Console: Cicetka bei jing
```
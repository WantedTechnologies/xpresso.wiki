With [xpresso](https://github.com/WantedTechnologies/xpresso) you can tokenize any English text in Java with a simplicity of [NLTK](http://www.nltk.org).

Tokenization:
```
import com.wantedtech.common.xpresso.token.Token;

String text = "English is hard. It can be understood through tough thorough thought, though.";

for (Sentence s : x.String.EN.tokenize(text)) {
	for (Token t : s) {
		x.print(t);
	}
}

Console: English
is
hard
.
It
can
...
```
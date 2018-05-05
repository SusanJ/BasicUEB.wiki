**Parsing** is an essential technology in computer science.  Parsing is how
computer programs  developed by humans using programming languages 
are automatically converted to the machine code that computers understand.  Providing a technical introduction to this huge
and important subject is way beyond the scope of this wiki. However,
by giving a few braille-based examples I hope to make it clear how
I've been using parsing to aid in automating the accurate translation of print 
documents to UEB.

The first step in parsing is *lexical analysis* which means that
a software application known as a lexer breaks up (tokenizes) the input into pieces, known
as tokens, according
to a particular specification.  Imagine a very simple specification for
text that instructs a lexer to treat the sequence "and" as a single
token and to otherwise treat individual letters as single tokens. The
lexer output for the input word "dandy" would thus be the three tokens "d", "and", and "y." This tokenization is conveniently illustrated as "d(and)y"
 using a format common to older braille manuals.

[Of course, if all someone wanted to do is to put parentheses 
around the occurrences of the sequence "and" in an electronic document, they could do it with
the "find and replace" feature of a word processor or text editor
rather than needing to use parsing.
Unfortunately, manual use of "find and replace" isn't adequate for translating
print to contracted braille.]

Before I get to the second and third steps, I want to first explain 
 how to create a lexer app.  There are a number of software tools that
create lexers but the one I'm using is  [ANTLR 4](http://www.antlr.org) which has some nice
advantages I'll describe in later wiki pages.  In order to create the desired lexer
the 
ANTLR 4 user writes a specification for the lexer known as a lexer grammar
and the 
ANTLR 4 app then
uses this lexer grammar to automatically generate the corresponding lexer
app. If,
for example, all someone wanted
a lexer to do is what I described earlier, the 
lexer grammar 
would only need these two lines:

```
      AND    : 'and';
      LETTER : [a-z];
```

[At this point braille transcribers might be thinking  it's not always correct to use a contraction
which is true.  It  used to be frowned on to use the
contraction for "and" in "Vandyke" and "bandog" although per Rulebook Sec. 10.3.1, the former
is permitted in UEB; I don't know about the latter. 
Later I'll explain how the use of ANTLR 4 simplifies dealing
with exceptions and other difficult issues.]

The second step in parsing is carried out by a second app known
as a parser. Parsers take the output of lexers as input for grammatical analysis. ANTLR 4 creates parsers using the same method as it does for lexers. The ANTLR 4 user writes a specification known as a parser grammar and ANTLR 4 automatically
generates the corresponding parser. An upcoming wiki page in this series
will provide more information about the use and purpose of parsers.

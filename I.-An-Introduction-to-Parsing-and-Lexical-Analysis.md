**Parsing** is an essential technology in computer science.  Parsing is how
computer programs that are written in programming languages that
humans understand 
are automatically converted to the machine code that computers understand.  Providing a technical introduction to this huge
and important subject is way beyond the scope of this wiki. However,
while I've discovered that utilizing the modern ANTLR 4 parser generator has
greatly simplified my own development of braille software, I am not aware of
any other braille software projects that utilize parsing technology.
My aim here is thus to provide a  few simple braille-related examples to introduce
this subject to others interested in braille software. Also, even persons with some
familiarity parsing technology may not be aware of the new support
ANTLR 4 provides for annotating a parse tree which, as will be explained in
later pages, is a truly wonderful way to translate the output of a parser
into a some other representation.


The first step in parsing is *lexical analysis* which means that
a software application known as a lexer breaks up (tokenizes) input text into pieces, known
as tokens, according
to a particular specification.  Imagine a very simple specification 
that instructs a lexer to treat the sequence "and" as a single
token and to otherwise treat individual letters as single tokens. The
lexer output for the input word "dandy" would thus be the three tokens "d", "and", and "y." This tokenization is conveniently illustrated as "d(and)y"
 using a format common in older braille manuals.

[Of course, if all someone wanted to do is to find
 the occurrences of the sequence "and" in an electronic document, they could do it with
the "find " feature of a word processor or text editor.
Unfortunately, manual use of such features isn't adequate for translating
print to contracted braille.]

Before I get to the second and third steps of parsing, I need to describe 
 how to create a lexer.  There are a number of software tools that
create lexers but the one I'm using is  [ANTLR 4](http://www.antlr.org) which has some nice
advantages I'll describe in later wiki pages.  In order to create the desired lexer
the 
ANTLR 4 user writes a specification for the lexer known as a lexer grammar,
supplies the grammar as input to 
an 
ANTLR 4 app, and the app
automatically generates the lexer corresponding to the input grammar.
 If,
for example, all someone wanted
a lexer to do is what I described earlier, the 
lexer grammar 
would only need these two lines:

```
      AND    : 'and';
      LETTER : [a-z];
```

[At this point braille transcribers might be worrying about automating
exceptions to the braille rules.
For example, it  used to be frowned on to use the
contraction for "and" in "Vandyke" and "bandog" although per Rulebook Sec. 10.3.1, the former
is permitted in UEB; I don't know about the latter. Hopefully, once I explain the third
step, it will become clear how  the use of ANTLR 4's tree-walker can simplify dealing
with exceptions and other difficult braille translation issues.]

The second step in parsing is carried out by a second piece of software known
as a parser. A parser uses the output of an associated lexer as input for grammatical analysis which 
the parser  outputs as
a parse tree. ANTLR 4 creates parsers 
using the same approach it uses  for creating lexers. The ANTLR 4 user writes a specification known as a parser grammar,
provides it as input to an ANTLR app, and the app automatically
generates the corresponding parser. An upcoming wiki page in this series
will provide more information about the use and purpose of parsers.

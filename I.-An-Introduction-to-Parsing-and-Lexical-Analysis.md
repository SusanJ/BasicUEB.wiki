**Parsing** is an essential technology in computer science.  Parsing is how
computer programs  written by humans are automatically converted to the machine code that computers understand.  Providing a technical introduction to this huge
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

Before I get to the second step, "grammatical analysis," I want to first explain more
about how to create a lexer app.  There are a number of software tools that
create lexers but the one I'm using is  [ANTLR 4](http://www.antlr.org) which has some nice
advantages I'll describe later.  In order to create the desired lexer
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

`AND: 'and';
 LETTER: '[a-z]';`
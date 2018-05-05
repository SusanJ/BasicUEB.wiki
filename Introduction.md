Welcome to the BasicUEB wiki! These posts are intended for persons with some
familiarity with English contracted literary braille. 

One goal of this project is to develop software for automatically translating entire 
non-technical print documents to
UEB contracted literary braille.  The project does not address real-time translation such as that 
supported by screenreaders and braille display.

A second goal is to learn  whether the approach of parsing a print document as the first step 
in translation  to braille is useful.  So far I've found it very effective.  In the past 
I'd previously written translators from print to EBAE using a variant of the 
well-known translation table (see [article](http://www.dotlessbraille.org/brlalgs.htm))
approach.  This experiment is thus to some extent an apples and oranges comparison in that 
it is both easier and
more difficult to translate print to UEB than to EBAE.

UEB is easier for several reasons.  One is that it does not use sequencing or lack of spacing between 
certain words and thus doesn't use the 
join word contractions (to, by, into). Another is that UEB explicitly specifies
the (currently 529) words where the use of shortforms as partword contractions is
correct. It also has a somewhat more standard treatment of hesitations and the
other special cases listed in the aove-referenced article.  

Translation to UEB can also be more difficult partly because its strategy to avoid ambiguity requires
careful attention to
an increased number of special
cases including numeric and Grade 1 modes and the Standing Alone rule.
It provides four built-in typeform
indicators plus three additional typeform indicators that transcribers can use for other
typeforms. 

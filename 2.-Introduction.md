Welcome to the BasicUEB wiki! These posts are intended for persons with some
familiarity with English contracted literary braille. 

One goal of the BasicUEB project is to develop highly accurate software for automatically translating complete 
non-technical print documents to
UEB contracted literary braille.  Note that the underlying technolgy
utilized in  this project is not appropriate for real-time translation 
(of streaming input) such as that 
provided by screenreaders and braille displays.

A second goal is to learn  whether this apparently new approach of *parsing a print document* as the first steps 
in its translation  to braille is useful.  So far I've found it very effective.  In the past 
I've  developed translators from print to EBAE using a variant of the 
well-known translation table (see [article](http://www.dotlessbraille.org/brlalgs.htm))
approach but I've not done that for UEB.  This will be to some extent and apples and oranges comparison 
for that reason and also because 
it is both easier and
more difficult to translate print to UEB than to EBAE.

Translation to UEB is easier to automate for several reasons.  In the first place, it was designed to
for that purpose by taking into consideration issues that affect automatic translation to EBAE.  (This does not necessarily mean that UEB braille is easier for braille readers to
interpret.  As one example EBAE uses only seven or eight indicators whereas UEB has over
50!) 
UEB  does not use sequencing or lack of spacing between 
certain words and thus doesn't use the 
join word contractions (to, by, into).  UEB explicitly specifies
the (currently 529) words where the use of shortforms as partword contractions is
correct. UEB's specifications for hesitations and 
other special cases listed in the above-referenced article are more detailed.  

Translation to UEB can also be more difficult partly because its strategy to avoid ambiguity requires
careful attention to
an increased number of special
cases including numeric and Grade 1 modes and the Standing Alone rule. 
It adds a capitals passage indicator that applies to passages that don't
contain small letters but can contain non-alphabetic characters in addition to capital lettres
which is in contrast to its capitals word indicator that applies only to
sequences consisting entirely of capital letters. It provides not one but four built-in sets of typeform
indicators plus three additional sets that transcribers can use for their choices of
of other typeforms. 

Planned upcoming wiki pages will explain what parsing is and how I've been taking advantage of it.

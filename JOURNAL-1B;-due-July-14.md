### read 10PRINT ch. 10 "Introduction" (PDF available at 10print.org) and answer the following in 100-150 words:
* what is the function of the "10" in the 10PRINT code, why is it there? why do we NOT use similar practices today?
* summarize briefly how the 10PRINT line of code works, in 1-2 sentences. why is the random function doing? why is the number 205.5 in there?
* what is the difference between software studies and platform studies? is this relevant to game development? why or why not?

***
ADD RESPONSES BELOW
***

Pedro Mont

The function 10 in the 10PRINT code is to denote the start of the coding text (usually coding in Basic each line went up in multiples of 10 (eg: 10, 20, 30, etc.).  It also allows the line to be called back using the GOTO function.  We don’t need to use numbering each line because we can allow a label to be attached to a target line, instead of a number.  In addition, most recent coding tools automatically number each line.

The 10 PRINT CHR$(205.5+RND(1)); : GOTO 10 line once ran, displays on screen the string character “\” or “/” corresponding to the ASCII code 205 or the ASCII code 206 respectively, followed with no spaces by another “\” or “/”, and looping the display of either character until the program is interrupted. The string character displayed each time is determined by the pseudorandom RND function of 1, which sequence is the same as the first seed number is always 1.

Software studies focus on the high level of abstraction of the code, emphasizing the investigation of processes, function, form and cultural context of the code.  This differs from platform studies, which focuses on the lower computational level – the platforms (hardware, operating system, virtual machines) required for code to run.  Both are equally relevant for game development as both fields are interdependent (code cannot function without hardware and vice versa) and necessary to develop a game.  For example legacy platforms can limit the amount of code able to run for a game.

***


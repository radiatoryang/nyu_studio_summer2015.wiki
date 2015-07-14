### read 10PRINT ch. 10 "Introduction" (PDF available at 10print.org) and answer the following in 100-150 words:
* what is the function of the "10" in the 10PRINT code, why is it there? why do we NOT use similar practices today?
* summarize briefly how the 10PRINT line of code works, in 1-2 sentences. why is the random function doing? why is the number 205.5 in there?
* what is the difference between software studies and platform studies? is this relevant to game development? why or why not?

***
ADD RESPONSES BELOW
***

Pedro Mont

The function 10 in the 10PRINT code is to denote the start of the coding text (usually coding in Basic each line went up in multiples of 10.  It also allows the line to be called back using the GOTO function.  We don’t need to use numbering each line because we can allow a label to be attached to a target line, instead of a number.  

The 10PRINTCHR$(205.5+RND(1));:GOTO10 line once ran, displays on screen the string character “\” or “/”, looping the display of either character “\” or “/” with no spaces in between until the program is interrupted. The character displayed each time is determined by the pseudorandom RND function of 1, which sequence is the same as the first seed number is always 1.

Software studies focus on the investigation of processes, function, form and cultural context of the actual code.  This differs from platform studies, which focuses the platforms (hardware, operating system, virtual machines) required for code to run.  Both are equally relevant for game development as both fields are interdependent and necessary to develop a game. 

***

Daniel Kimsey

The 10 in 10PRINT is referencing the starting line number, which by convention was typically in multiples of 10. This was to allow ease of maneuvering through the code and referencing lines. Because we can now locate lines of code by attached labels, specifying line numbers is no longer necessary.

The 10PRINT code works by ordering the display, or 'printing', of a character, in this case either a forward or back slash, repeatedly and randomly until the program stops running. The 205.5 is present because math for the Commodore used floats, which would automatically be rounded down, and the numeric designation for \ and / are 205 and 206, respectively. So the random function pseudo-randomly (according to a seed value) adds a value between 0 and 1 to 205.5, which after rounding will result in a 205 or 206 result.

Software and platform studies are both integral to game development. With the focus of software studies on the shape and context of code, and the focus of platform studies on the elements which allow code to run, a game developer versed in both will have a breadth of knowledge and perspective to apply to their craft.

***

Ryan Cavanaugh

The "10" is the line number. This provides a reference for the GOTO function to re-execute the line. We no longer use line numbers in code; specific lines of code can be referenced using a label or function.

The 10PRINT line prints out a maze one character at a time over the course of 15 seconds. "205.5+RND(1)" is there too generate each character; CHR$(205) will return the graphic resembling "\" and CHR$(206) will return the one resembling "/". 

Software studies focuses on the high level characteristics of code such as form, function and context in which it is written. Platform studies focuses on the hardware and software (operating system) used to execute code.  Using both of these systems to examine game development, one can deepen his or her understanding both of a game's code and its platform. This understanding can help produce better games and better platforms to support the creative freedom of developers. 

***

Sarah Doukakos

10 indicates the line number, which was helpful for going back to an earlier line since some systems didn’t allow users to scroll back. We don’t use it today because we can attach a label to a certain line instead of a line number. 

The 10PRINT code generates a maze-like pattern which is a result of the way rounding was indicated with slashes (\ or /). The random (RND) function returns a number between 0 and 1. The 205.5 float would be rounded to either 205 or 206, creating the pattern of slashes. 

Software studies looks at the cultural forces and technical limitations that shape code, and how programming is shaped by human experiences. Platform studies looks at the hardware and operating systems that software runs on. Both shape game development since there are certain values, hardware limitations, and methods that are accepted as the basis on which games are created. 
   
***   
Jillian Zhong   
The “10” is the line number. It is there so that the line can be easily referenced by the program as well as found when editing. We do not use similar practices today, because we can attached labels rather than using non-descript line numbers.   
The program is a loop that runs until the user stops it, printing out either “\” or “/” each time it passes through the loop. 205 is “\” and 206 is “/” so depending on what decimal the random function generates, the program will round up or down from 205.5 and print a symbol.   
Software studies concern the cultural as well as technical components of the history and practical usage of software (code), while platform studies concern the physical components that run software. Both are relevant to game development, as they cover the cultural impact of technical limitations and innovations in video games.  

***

Alicia Stott

The function of the first “10” in the 10PRINT code is to indicate the line the program is beginning on. It is there to make the program more readily editable and readable to its programmer and any subsequent one. It was thought that writing lines in increments of 10 was best in the event additional code needed to be added in between. More contemporary languages do not use this convention both because computers have more memory and thus much larger programs can be written on them and because ‘labels’ can now be used instead as reference points within the code.

The 10PRINT program ‘endlessly’ and randomly (RND) prints the corresponding ASCII character to either the number 205 or 206 (/ and \ respectively) to create a maze like appearance on its display. 205.5 is utilized because BASIC relies on floats and by either adding or subtracting from that number the program either rounds down from .5 or up between anything greater than .5 to 1.  

Platform studies is the study specific physical devices we execute software on and how we relate to them in cultural, historical, and practical contexts. Software studies also addresses these contexts, but instead examines the software and their programming languages that are used on platforms, but are not necessarily tied exclusively to any specific one.
 
***

Harry Rabinowitz

The 10 in the 10PRINT code signifies the line number, specifically the starting line number of the code. In BASIC, using line numbers in multiples of 10 allowed coders to more easily navigate and adjust the code, as there was no scrolling or attached numbers like there is now.

What the 10PRINT code actually does is print the forwardslash and backslash characters. It prints these two characters randomly, over and over until the program stops. The reason the function is random has to do with the number 205.5. 205.5 was used instead of 205 because BASIC only accepted floats. Because the code is randomly adding values between 0 and 1 with RND(1), the ending value will either be 205.5 or 206.6, rounded to 205 or 206. In BASIC, 205 and 206 happen to correspond to the forwardslash and backslash characters. 

Platform studies is the study of systems that run software, such as hardware and operating system. Software studies is more a humanities, focused on the history, cultural impact, limitations, and meaning of code in our world. Both are important to game designers and developers.

***

Danny Kim: 

The 10 in 10 Print designated the conventional starting line number in BASIC. Numbering in numerations of 10 allowed for easier reference when going back to the code. More modern languages allow attaching a label to the target instead of a line number, which is more convenient to branch out to a particular statement.

The 10 PRINT CHR$(205.5+RND(1)); : GOTO 10 line of code produces a pattern of characters one line at a time using forward and back slashes filling the screen until the program is ended. RND is a function that returns a pseudo-random number between 0 and 1. 205.5 is used because all math in Commodore BASIC used floating point numbers, which would be rounded down
pseudo-randomly adding a value of 0 or 1 to 205.5

Software studies may include the considerations and reading of code, however it generally focuses on the study of the process of code and it’s cultural context. Platform studies focuses on the physical hardware and software the code runs on in a lower level. Both are important to game development in that they look at code on cultural and technical level. 

***
Alex Romoff:

The 10 in 10 PRINT is a reference to the line number. It was primarily used as an organizational tool. Today’s code writing programs are anything but BASIC (ha ha!) and have a fluidity to them and an ease of use that allows us to no longer need such conventions as labeling lines of code for easier access.
This famous line of code printed a series of ‘/’s and ‘\’s in a pattern until interrupted. In BASIC each symbol was assigned a numerical value, the two for the above symbols being 205 and 206. BASIC only dealt with floats and therefore 205.5 was used.
Of course both software studies and platform studies are relevant to game development. It’s very simple really: games need software; games need platforms. The code itself, the software, is crucial to the game development process, as are the platforms (the engines, the systems etc).

***
Will Zhou:
The 10 in 10PRINT specifies the line number. In BASIC code line numbers were explicitly specified so that programmers could go back to the command on that line, using the GOTO command. We don't use it today because we name our functions instead. Using numbers is also worse because you can only insert so many lines of codes in between one line and the next before all of your GOTO commands need to be changed.
The 10PRINT line prints the ASCII character corresponding to the number 205 or 206, and repeats this until the program is stopped. The way we arrive at either 205 or 206 is by adding a random float between 0 and 1 to 205.5. When this result is greater than 205.5, BASIC rounds to 206, and when it is less than 205.5, BASIC rounds to 205. 205 prints a backslash glyph and 206 prints at forward slash glyph. This repeats in a random fashion via GOTO 10.
Software studies analyze software systems and look at their cultural and social impacts. Platform studies, on the other hand, look at the relationship between hardware and software but also at their cultural and social impacts. The difference between these two is not relevant to game development, but both are important for game development. Understanding the software's impact, and then the way the game's interface (controller, screen) influence the software and culture, directly affect how and what we develop.
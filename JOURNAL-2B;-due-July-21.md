### JOURNAL: read 10PRINT ch. 25 REM PORTS TO OTHER PLATFORMS

- what qualities make for a "good" port in game development?
- describe one change the authors made to port 10PRINT to a different platform, and why they did that
- what is an esoteric programming language? why do they exist?

--

Pedro Mont

A good port in game development is one that manages to identify and preserve the essential qualities of the game in the new hardware.  Those qualities may be different from game to game (eg: art style, gameplay, pace, etc.), but it’s the overall package that makes the port “good” in relationship to the original.

One of the changes the authors made to port 10PRINT into the Apple II was to use the slash and backslash characters, since the PETSCII diagonal lines from the Commodore 64 where not available at the Apple II.  The slash and backslash characters were not adjacent on the ASCII (47 and 92 respectively) so an additional multiplications were necessary for the code to work.  Even with the more complex Apple II code, the result is not exactly the same since the slash and backslash ends do not meet horizontally or vertically and cannot be drawn next to each other therefore showing a disconnected pattern.

Esoteric programming languages are created code conventions that test the limit of the programming language design and have their own aesthetic properties.  For example PATH offers a syntactically constrained language.  According to the authors, the objective of such language is to confuse and amuse, but personally seems like a way for programmers to show superiority by bending current code “laws” or “conventions” to their will.

--

Daniel Kimsey

The qualities of a "good" port depend upon its desired result. If the goal is to create as faithful a translation as possible, accuracy is highly valued, as is the invisibility of any necessary changes. If the goal is to create a similar experience while optimizing for a different system, improvements to the original design and creative use of the new hardware are preferable.

A change made to 10PRINT in order to port it to TRS-80 Color Computer was the use of RND(0) instead of RND(1). This is because the RND command works differently, generating a random number between 1 and the given number. So RND(1) would always result in 1, while RND(0) gave a float between 1 and 0.

Esoteric programming languages are those that eschew the accessibility, ease of use, readability, and efficiency of more commonly accepted languages, instead placing value in other qualities. They exist as a rejection of stagnation and an attempt to push the boundaries of programming through self-examination.

--   
Jillian Zhong   
A “good” port recognizes the characteristics that define the original game and successfully implements them in the new platform. At the same time, these features have to be optimized depending on the platform. A “good” port would balance technical requirements with faithfulness to the original, while placing emphasis on the defining characteristics of the original game.   
The Apple II uses an implementation of BASIC that is similar to the Commodore 64’s. Although this makes the syntax of the port similar to the original, the Apple II has to use slash and backslash characters which do not have adjacent codes. This makes the code for the random selection between the characters longer and more complicated.   
Esoteric programming languages are programming languages that may ignore the conventions of efficiency and readability. They were created to explore the limits of programming language design.   

--
Danny Kim:

A good port analyzes the aspects of the game and tries to find a balance that faithfully mimics the qualities of the original, while trying not to sacrifice the experience and spirit of gameplay. Good ports usually involve some sacrifices as well as some possible improvements to the original game.

One change to 10 print used to port it to Perl was to use unicode characters 9585 and 9586 as the diagonal lines. Which helped produce a similar result to 205.5+RND(1). Where a random number is selected between them. This in conjunction with using redo to loop back to the beginning and enclosing with curly braces produced an image with no gaps and made the image look more maze like. 

Esoteric languages are programming languages that have their own unique aesthetic properties that are different from conventional programming design. Mostly they are created to test the boundaries of computer programming languages.
   
---
Sarah Doukakos

A good port cuts to the core of a program and executes what is essential about it, while adapting to the new system it's used in. These often involve decisions about what elements are the most important, if improvements should be made, and considerations about the new hardware it's used on.

For the Apple II, the character numbers had to be taken into consideration. The back and forward slashes weren’t next to each other but, were assigned the numbers 47 and 92. This changed the RND behavior as well, to make sure the result was either 47 or 92 for each character added. This added complexity to the formula for the sake of preserving a similar appearance.

Esoteric programming is about exploring what can be done with code when ease of use or efficiency aren’t determining factors in “good” code.

--
Ryan Cavanaugh

I think the best ports preserve not only the mechanics of a game but the game's feel as well. This may mean adjusting the interface if the controls are different on the new platform or even adjusting the aesthetic if the method of display is radically different (such as a PC game ported to a VR platform).

When porting 10PRINT to the Apple II, the authors were forced to use the slash and backslash characters for the maze walls, as the PETSCII characters are not available. This results in a more complex statement because the slash and backslash are not numbered adjacently in ASCII. Additionally, the maze it produces is not as compelling. Adjacent slashes and backslashes do not touch each other, so this would be a very easy maze.

An esoteric programming languages are often difficult to read and understand languages which defy standard programming language rules. They are developed by programmers to experiment with programming language design and reveal aspects of canonical languages we may take for granted.

--
Alicia Stott

A good port is one that stays as faithfully to the original game (mechanics, aesthetics, game feel, etc.) as possible despite differences in the original and new hardware. However, I believe in cases where the game is dated or was poorly translated or localized, that improving on the quality of the text is acceptable and in fact providing a more accurate translation in the case of games on the international market is another way of staying faithful to the original game.

One of the changes the authors made in the case of porting 10PRINT to the Apple II is in having to add in additional mathematical properties to the code in order for it to mimic the result of running 10PRINT on the Commodore 64. This is because unlike the PETSCII on the Commodore 64, the ‘/’ and ‘\’ character values are not adjacent to one another and are instead 45 values apart. So the additional mathematical commands are used to circumvent this difference between the two hardware types.

An esoteric programming language is created not for the purposes of efficiency or usability, but instead to push the limits of programming and code for the purposes of exploration, aesthetics, and/or commentary on programming and code itself.

--
Harry Rabinowitz

A good port is game development is one that preserves the original, one that, as closely as can be, accurately runs original game on new hardware and software. A pitfall of many ports is attempted to improve upon the original or “simplify” it using new hardware.

The authors ported 10PRINT onto the TRS-80 Color Computer and, in addition to making the changes they made porting to the Apple II, had to change the RND from RND(1) to RND(0). CoCo changed the RNG command from a random number including 0 to a random number between 1 and X. Meaning RND(1) will only ever choose 1. RND(0) on the other hand, selects a float between 0 and 1. Multiply that by 2, and you have something similar to the original 10PRINT.

Esoteric programming languages are languages that may forgo standard simplicity and easy of use for other strengths, such as minimalism, beauty, or commentary on code itself. An example is PATH, a language that borrows from other esoteric languages and uses “\”, “/”, “v”, “^”, “<”, and “>” to move and flow the code.

--

Alex Romoff

A good port generally is one that maintains the core elements of the original. ‘Game feel’ is a key component of this. Additionally, should the technology you are porting to be superior, improvements are often ideal for a good port.
When ported to the Apple II, the characters were not the same, and thus, 10PRINT was changed slightly in order to maintain the integrity of it yet maintain the original’s core elements. The assigned numbers for the front and back slash were no longer next to each other and because of that the code had to be modified.
Esoteric programming languages exist as a way to sort of circumvent traditional programming languages. They are an unconventional and often inaccessible in order to examine and explore other aspects of coding.

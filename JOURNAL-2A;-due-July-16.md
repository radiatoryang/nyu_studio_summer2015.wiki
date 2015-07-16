- read 10PRINT ch. 15, write 100ish words that addresses the following:
- the text argues that a Commodore 64 emulator has certain limitations vs. an actual Commodore 64 machine... what are those limitations? are they based in hardware or software?
- is the 10PRINT variant in figure 15.5 a better or a worse version of 10PRINT? why?
- what is the point of the "random sound" section at the end of the chapter? 

***
ADD RESPONSES BELOW HERE
***
--
Daniel Kimsey

The limitations of emulators in this instance seem primarily related to hardware. Emulators aren't able to bring the same interfacing experience of the Commodore 64's keyboard and screen visuals, and the process of saving data is far easier and thus not accurately simulated. 
The 10PRINT variant is neither better nor worse than the original. The value of either depends entirely on what sort of output the user is interested in, and whether they care about the relative complexity of code. While the original 10PRINT may be more concise, that matters little if the generated pattern isn't the desired one.
The point of the random sound section is to drive home that the same basic coding concepts and patterns can be used in multiple ways, though some may involve more complex code to get working than others.

---
Sarah Doukakos

The limitations in a Commodore 64 Emulator are based in hardware, as the author notes the differences in keyboards in modern computers as compared to the keys of the Commodore 64, as well as the differences in displays.

The figure in 15.5 is a worse version of 10PRINT, as the code is more complex and the resulting pattern looks jarring and lacks the feeling of symmetry and simplicity that the 10PRINT code has.

I think the sound section in this chapter is demonstrating the complexity required to create a randomly generated set of sounds as compared to a randomly generated image. 

---
Pedro Mont

The Commodore 64 emulators have hardware limitations: (1) Modern keyboards don’t have Commodore 64 keyboards’ graphic characters and remapping is not straight forward, (2) Composite video monitor felt more bright than current LED screens and (3) Pixels drawn by emulator are overly crisp compared to the original. 

Figure 15.5 (four walls) feels less elegant and lack simplicity because the PETSCII wall characters are not numerically adjacent to each other, so it cannot be addressed with a single number and a random like the original 10PRINT.

The random sound section is to point out that is more complex to manage sounds than graphics on Commodore 64 BASIC.

---
Harry Rabinowitz

The Commodore 64 emulator has a few limitations versus the original 64, mostly in hardware, but a few in software as well. For one, modern keyboard do not match up to the 64 graphical characters, and rebinding them to match is a pain using emulation. Additionally, modern LED screens display 64 programs differently, making the pixels “overly crisp”.

The 10PRINT in figure 15.5 is a worse variant of the original 10print. Because the thickness of the lines can vary in this code, the maze created is visually messy. Additionally, the code is much longer and less elegant.

The ending section on random sounds is there to prove a point about coding, BASIC, and the POKE command. It is showing how the same knowledge used to create 10PRINT can be used to create musical tones on the 64, and how this process is similar but more challenging.

---
Alicia Stott

The limitations outlined in the chapter are primarily hardware based. As the authors state, since the Commodore 64 is a unique machine that our contemporary hardware has difficulty mimicking the machine precisely, due to issues ranging from keyboard mapping to using a much older monitor or TV versus a newer LED screen which distorts the graphical display.

It depends. As a more accurate representation of a traditional maze structure it does this much better, but aesthetically it’s less appealing both visually and in the code, as the eponymous 10PRINT is more elegant on both fronts.

The Random Sound section is included as an example of how BASIC is much more suited for graphical programming rather than something like music and a way of demonstrating how much more complex these non-graphical programs are comparatively.

---
Ryan Cavanaugh

The authors bring up hardware limitations that come with an emulator such as how the modern day keyboard and monitor differ from those used with the original computer. The authors argue that the 10PRINT variant in figure 15.5 is less elegant for a couple reasons. Firstly, the characters are not adjacent to one another in the PETSCII character set as the "\" and "/" symbols are, so the code has to be a bit longer. Secondly, the maze that appears has walls of varying thickness thanks to certain lines being parallel and adjacent. This seems more messy. The "Random Sounds" section at the end is there to highlight how much easier it is Commodore 64 BASIC to work with sounds as opposed to graphics.

---
Danny Kim

While emulators can be useful to conceptualize the software aspects of a computer, they lack the original hardware experience. The keyboard layout and commands are different and difficult to translate on a modern keyboard. What we see on a screen will also be different from the TV screen used on the Commodore 64.

The 10 PRINT variant on figure 15.5 doesn’t seem as aesthetically pleasing. The code also seems more complex. It seems to lack the simplicity and elegance of the original. 

I found the random sound section interesting in that in line 10 the programmer needs to set up the sound chip first and then require lines to set up the desired result. Seems a lot more complex then just writing one line of code. 
   
---   
Jillian Zhong   
   
The limitations are based in hardware: the keyboard characters are printed differently on the Commodore 64 than a modern keyboard, the display quality on a composite monitor is different from a modern LED monitor.   
The 10PRINT variant in figure 15.5 is not as elegant as the original 10PRINT in code and in design. This version chooses between 4 characters that are not adjacent, causing the code to be more complex and messy. The resulting design is maze-like; however, the variations of the thickness of the “walls” gives the design a messy appearance.   
The random sounds example takes the idea of randomly selecting a character and printing it to randomly selecting a sound and playing it. The section shows how it is much more complex to do the equivalent of 10PRINT with sound.

---
Alex Romoff

While emulators are great for recreating old technology it does come with some drawbacks. Here it seems to be hardware based. The keyboard used at the time was different than the one used now and therefore the interface is completely different and potentially confusing. 
My smartass answer is that the original 10Print code is better because that’s the code the book is based on!
The purpose of the random sound section at the end is to illustrate the difference in complexity between different aspects of coding despite the fact that the end product can seem relatively simple.

---
Will Zhou

The authors' limitations are rooted in hardware, not software. Current hardware can emulate Commodore 64 software with near-100% accuracy. The issue is the interface: modern keyboards don't match the 64's characters, and emulators require rebinding keys. Displays are also different: the Commodore used a CRT display while most modern displays are LCDs. This means that graphical rendering on LCDs has higher fidelity, which reveals the relative low-quality graphics of the time. Furthermore, the feel of typing on a specific keyboard with a specific screen specific to the 64 cannot be replicated.

Fig 15.5 is neither worse nor better. The designs are different, so saying one is worse than the other is similar to claiming people can have taste in music. There's no bad taste in music because all of it is based on opinion. Likewise, the Fig 15.5 10POINT might be more aesthetically pleasing to someone that wants varied thickness in the lines, or likes more verbose code and dislikes the single line 10PRINT.

The random sounds portion showed that using BASIC and Commodore 64 for musical production is much more complex than graphical applications. Although the process is somewhat similar to creating the graphical 10PRINT, it is much more in-depth and challenging. 
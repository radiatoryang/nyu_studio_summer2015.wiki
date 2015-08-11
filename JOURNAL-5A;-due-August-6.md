# first, google The Witness and watch a video / or read a preview of this game
# next, read Working on the Witness pt. 7 by Casey Muratori http://mollyrocket.com/casey/stream_0015.html

- Why does Muratori call it "The Nebraska Problem"?
- What do you think Muratori's AAA job title would be? (see "The Door Problem")
- In the end, what implementation does Muratori use, and why?
- Did Muratori spend too much time on this problem, or the right amount of time? Why?

***
add responses below here
***

--

- Pedro Mont

Muratori calls the grass distribution pattern coding problem (seeing long narrow gaps between rows), the Nebraska problem, because of the resemblance it had to the cornfield he saw during a trip through the Nebraska highway.  At the end, he ended up using the staggered concentric intersection method which left no gaps and also minimized the amount of “points” used.

Based on his blog, it seems Muratori is a background artist or artist, whose job is to make the environment seem as closer to life as possible while minimizing the assets needed to be rendered for the game to run smoothly.
Personally, I believe the insight “randomness is never optimal” makes all the iterations and time spent on the problem seem well worth, as the insight can apply to several other areas of development. (and other projects)

--   
- Jillian Zhong   
Muratori calls it “The Nebraska Problem” because the visual gaps in between the grass billboards resembled the gaps in between the corn rows seen on his trip through Nebraska.   
Muratori seems to be an engine programmer as he works on algorithms for optimization.   
He ended up using a concentric intersection pattern with staggered rings so that there were minimal gaps and a more irregular appearance.   
Muratori spent more time on this problem than necessary as it was not even put into the game. Also he states that the new pattern, while impressive, is probably not necessary to implement in games.   

--
- Sarah Doukakos

Muratori calls it the Nebraska Problem because the grass reminded him of the corn in Nebraska: seemingly planted in a way that the eye can't see a pattern, but at the right angle you can see the rows of the corn and the gaps between them, and realize it's artificial.

He's definitely a programmer, potentially either a tools programmer or engine programmer. He spent time searching for a way to create something random, but he realized that there are limits to "random" output since they always end up creating a visible pattern that the eye can catch. He eventually created a system of overlapping circles to create an appearance he thought looked more irregular and less like a repeated gap that a player could easily find. He probably did spend more time than needed, similar to the part of the door problem where the player doesn't even notice the door in the game. It might not be something the player notices, but had there been a regular gap, they definitely would have been reminded of the limitations of a game world to create a space that doesn't look created by someone.

--
- Ryan Cavanaugh
- Muratori calls his problem "The Nebraska Problem" because the spaces between grass that appear at certain angles are reminiscent of the spaces that appear between corn rows in Nebraska when they're viewed from certain angles.
- Muratori's AAA job title would likely be Gameplay Programmer. Although the code written to generate his grass pattern isn't an essential part of the gameplay, it's part of how the world is created.
- Muratori's final implementation was staggered concentric intersection. The key was generating curved lines of grass instead of a random generator. Concentric intersection means placing grass allong point where concentric rings of two large circles intersect. To avoid the obvious curved pattern this produced, Muratori staggered every third concentric circle ring. This means plotting grass along smaller, staggered rings which are harder to notice.
- He spent too much time on this problem in my opinion. He should have shared his problem with more people, someone could have told him to use curved lines before he spent all that time writing new algorithms.

--

- Alicia Stott

He calls it the Nebraska problem because of his experience driving through Nebraska and seeing the corn fields along the highway. He observed how for the most part the fields seemed so dense there were no gaps present, but seen at the right angle it is obvious this is not the case. He compared this reality with the issues he was facing regarding the density of the grass assets he was working on an algorithm for. 

I think his title would be something along the lines of an engine developer as he’s creating algorithms for the assets’ behavior, not generating the assets himself as an artist or modeler would. 

He uses a concentric circle method in the end in order to give the illusion of more random gaps so it wasn’t as obvious they were there so often and in a recognizable pattern.

I believe he spent too much time on this, especially since he’s working on a game that’s been in development for almost 6 years. The gaps in the grass don’t look all that bad, in fact the picture showing the super dense grass looks strange to me.

--
- Harry Rabinowitz

He calls it The Nebraska Problem because, similar to rows of corn in Nebraska fields, the grass in The Witness had numerous patches when viewed from certain angles. This is similar to viewing a cornfield from the side.

Muratori is likely a Core Engine Programmer, unless he is also working with the tools used to place the grass, in which case he would also be a Tools Programmer.

In the end, Muratori used a staggered concentric intersection implementation. He reached this conclusion by figuring out that, to create a minimal, dense patch of grass, a random method was not actually the best method. Since the grass is always on a plane, he took two axis with different curvatures and built along points where they intersected. Then he staggered those intersection by changing the radii of intersecting circles. The solution created a dense patch of grass with minimal amounts of actual grass points and no visible rows from any viewing angle.

I wouldn’t say he spent too much or “the right amount of time” on this problem. “The right amount of time” seems subjective. Personally, I think The Nebraska Problem was one worth the time Muratori spent on it, considering the abundance (and beauty) of the grass featured in The Witness. Especially for an atmospheric game like this, making sure your environments are both appealing and optimized is very important.

--

Danny Kim

Muratori calls it the “Nebraska Problem” due to how his grass pattern looked similar to how rows of corn are grown in Nebraska. If you look at the corn crops at certain angles you can see gaps and this was the same issue he was having with his grass algorithm. 

Muratori seems to be a Environmental Engine Programmer as he is trying to create realistic looking grass through code without taxing the players graphics card so it can focus on other visual aspects of the game.

Muratori used a staggered concentric intersection. Figuring out through trial and error that randomness wasn’t the optimal solution to create a patch of grass that doesn’t have gaps.

The amount of work spent on this may seem pointless, but it seems he learned a lot from the experience and probably helped him look outside the box and solve other troubling algorithm issues in the game. 

--

-Daniel Kimsey

Muratori refers to the issue as "The Nebraska Problem" because his attempts to place grass efficiently resulted in linear gaps when viewed from a certain angle, similar to the corn fields he had previously seen in Nebraska. I would categorize Muratori either as an environment artist, based on his subject matter of something like vegetation and its appearance, or a systems programmer, due to his focus on optimizing performance for asset placement. Muratori's final solution to the problem was to use a staggered concentric intersection pattern,  abandoning noise entirely in favor of a solution that, while appearing random from the player's perspective, was neither random nor as taxing on the system as his previous attempts. If he is being truthful about how much he learned from the experience, then the value of this new knowledge must be weighed against the other tasks he could have performed using that time. If working on this problem gave him insights that allow him to perform better in the future, then I would say the time was well spent. 

--
- Alex Romoff

Muratori calls his problem the ‘Nebraska Problem’ because much like rows of corn in Nebraska, his blue noise generated grass had too many perfect rows instead of looking naturally dispersed. 
Muratori seems to be a Core Engine Programmer because in the article he admits that he himself did not write the original code but that he is trying to a find a way to make it use less graphics horsepower.
Muratori uses a staggered concentric intersection pattern in order to fix the problem. Instead of now being generated randomly and creating weird gaps and lines, the pattern is now set to generate on a curve in order to look fuller while using less grass.
I don’t think Muratori spent too much time on this problem. With hindsight it’s easy to say the solution was obvious and shouldn’t have taken so long but when you’re developing something you want it to be perfect and in the end he was able to make an improvement so I would say that it was worth it.

--
- Will Zhou
He calls it the Nebraska problem because blue noise-generated grass creates patterns that look like corn fields in Nebraska (evenly spaced rows, creating empty lines). Muratori is an engine programmer, or perhaps a systems programmer. He is looking for ways to optimize code that generates grass, which fit these job titles.
In the end, Muratori chose to use a non-random implementation by creating staggered concentric grass. By using a staggered concentric pattern, he avoids having to generate a field at random and thus has finer control over the issue he wants to solve. Furthermore, the concentric method solves his problem while using less nodes (and therefore less GPU/CPU cycles) than the blue noise implementation.
Muratori didn't spend too much time on this problem. His job was to implement grass, and he did it in an innovative, resource-saving way. His solution is notably better than a blue noise solution, and he didn't (at least according to this one post) miss any deadlines because of it. So long as he is meeting his temporal obligations we can't say that he spent too much time on it.
# JOURNAL 3A: MIDTERM PLANNING AND PROTOTYPING

- write a 2 sentence "pitch" for your project; (1) what the player character wants and why they can't get it, (2) how they solve the problem. 
(e.g. "Robert must escape his students but he needs to gather his things. To escape, Robert must find his laptop and phone and jacket, and then run to the elevators.")

- generate 2+ "task board" cards for each User Story, even if you already did them
(e.g. "make student-monster models in Maya", "build basic floorplan in Unity")

## user stories:
- I want to LEARN about a moment from your life, recent or not recent. 
(What will help the player recognize the intended emotion / experience goal?)

- I want to MOVE around a game world. 
(Walking, running, driving, sailing?...)

- I want to PERFORM a special verb other than basic movement. 
(What will feel relevant to your character and experience goal?)

- I want to RECOGNIZE the game world as a particular place / situation.
(Where / when is this place? How will we know, what will it look like?)

- I want to ENCOUNTER a problem and OVERCOME it.
(What is the problem? How will the player know it? How will they know how to solve it?)

*** 
ADD YOUR ENTRIES BELOW HERE
***

- Ryan Cavanaugh

Ryan wants to race down the steepest hill in his neighborhood on his brand new skateboard, but he doesn't know where it is! He solves this problem by riding his skateboard around the neighborhood to find it.

Tasks:

	Build basic floorplan of neighborhood
	Make model of Ryan on skateboard
	(May need to do Maya modeling for curved streets)

User Stories:

	Player recognize emotion/goal:
		Create audio of parents wishing a Happy Birthday and mentioning new skateboard
		Implement map of neighborhood in corner of screen that is illuminated as the player moves around

	Movement:
		Implement skateboarding movement which is relative to grade and doesn't slide laterally
		Implement walking movement which allows for strafing (to avoid cars!)

	Special verb:
		Add spacebar detection to switch between walking and skating
		Adjust max speed and character avatar when switch occurrs

	Recognize game world:
		Model Ryan's house (where he starts) as the Hero prop
		Create a few plain models of houses to create neighborhood
		Model road block as detail prop to block off neighborhood sections in game

	Encounter and overcome problem:
		Create audio of friend mentioning the big hill and Ryan saying he wants to find it
		When the hill is encountered, play audio of Ryan being happy and some congratulatory text and maybe even visual effects 

--

- Pedro Mont

Jose must go through the airport process in order to get to his gate on time.  He will need to navigate the check-in counter, go through the TSA checkpoint and finally finds his gate before the plane departs.

User Stories:

LEARN the process of going through the airport checkpoints:  
- Design Jose and luggage
- Add Timer set urgency to processes

MOVE slowly through the airport checkpoints: 
- Make Jose walk around the airport
- Create airport layout

PERFORM pushing luggage, other passenger and other obstacles to get to the gate
- Create obstacles like luggage, passengers, lines, x-ray machines, counters, etc.
- Design the line speed and airport obstacles

RECOGNIZE the place as an airport
- Craft airport-like scene, designing counter, terminal, gates 
- Make TSA environment feel “real”; use the TSA Logo and colors

ENCOUNTER checkpoints / gates to pass through the airport process
- Jose will have to push the luggage into the gate, then push people to go through the TSA checkpoint and finally find the gate before the timer runs out
- Hints (messages) will guide the player through the objectives

--

-Daniel Kimsey

 It's time for bed and Daniel wants to change into his pajamas, but whenever he starts undressing a diabolical genie begins flying up from the earth's core really fast to do butt stuff to him. Flail Dan's limbs about and roll around to get those clothes off and those pjs on, before the genie reaches the surface and Dan has a bad time.

LEARN of the situation Dan faces and what he must do:

-Create brief scene of genie model rising upwards spouting threats

-Implement a genie tracker/timer across the top of the screen showing how long the player has before it arrives

-Make use of appropriately terrifying/heart-pumping music

MOVE through the environment to find Dan's pajamas:

-Implement two movement modes, walking and rolling on side, with a way to toggle between them

-Give Dan a simple jump ability while in walking mode

-Map out nightmare style bedroom with obstacle locations

PERFORM the act of flailing around Dan's limbs to take off and put clothing items:

-Create a user input to make Dan's limbs rotate rapidly

-Have Dan's clothes fall off after enough limb movement, or be put on if they are nearby and he has nothing on

RECOGNIZE Dan's surroundings as a child's bedroom warped nightmarishly by sheer panic and terror:

-Create bizarrely shaped/sized furniture and detail models 

-Create one more detailed model marking the location of the final piece of Dan's pajamas (bed? toybox?)

ENCOUNTER the problem of finding the pieces of Dan's pajamas and putting them on before time runs out:

-Create specific obstacle models Dan must roll under or jump over to reach his pajamas

-Give the player hints on how to proceed, as well as periodic messages to indicate the genie's advance

--

- Sarah Doukakos

Sarah has finally found the perfect spot to sit on the couch, but now her coffee is out of reach. She won’t move from the couch, but there is a convenient assortment of three objects nearby she can use to bring the coffee closer to her.

Tasks

LEARN via Environment
- Room setting
- Couch: Either an invisible box on the couch OR a “floor is hot lava” scenario
- Table
- TV

MOVE in Set Place
- Player character: Can lean, and move slightly within the couch range
- Action: Model a cube for the lower half of movement, and a separate cube for the upper half/arms

PERFORM moves like Throw/Nudge
- Player can use objects
- Throw 
- Poke/nudge

RECOGNIZE the situation through the Object/Environment creation
- Super ball
- Pool cue
- Book

ENCOUNTER the problem of limited player movement and OVERCOME it by clever use of surrounding objects




--

- Harry Rabinowitz

DH must conquer the bunny hill before he is allowed on the ski-lift. Learn to balance, not fall-down, turn, and jump, and conquer the bunny hill without falling down!


LEARN how to not fall on your face! LEARN balance!
- Frustration in initial control. For example, you will fall down if you reach a certain speed. If you try to turn with a certain speed (less than going straight) you will fall. If you go over a jump without slowing down and entering the jump position, you will fall down. 

MOVE down a ski-slope!
- Snowboarding only.

PERFORM awesome turns and jumps...eventually.
- Turning “carving”, jumping, once you figure out how.

RECOGNIZE the game world!
- A scenic bunny hill filled with snow, trees, slopes, and the eye-catching ski-lift you will reach.

ENCOUNTER difficulty not falling down!
- The problem of control. As with learning to snowboard, learning to not fall on your face is hard. The in-game controls will mimic this difficulty. Hints will be given to the player via text (or VO).

--

- Will Zhou

I want to take a selfie with this manta ray, but it's hard to catch because I am bad at swimming but the manta is good at swimming. I reach the ray by navigating through the reef and getting close enough to snap a selfie (the ray follows a set circular path).

User stories:

    LEARN about what it feels like to dive for the first time.
       - 1. Make controlling movement feel difficult.
       - 2. Model a ray in Maya so that the player will feel wonder/amazement when chasing it.

    MOVE with normal lateral movement.
       - 1. Code lateral movement.
       - 2. Test lateral movement.

    PERFORM diving and moving through water.
       - 1. Code swimming up and down.
       - 2. Code "water-like" inertia.

    RECOGNIZE that we are underwater, diving in a coral reef.
       - 1. Model coral in Maya such that its recognizable as a coral reef.
       - 2. Code underwater fog and breathing bubbles.

    ENCOUNTER the problem of chasing the ray.
       - 1. Make ray stand out from the coral reef.
       - 2. Create starting UI element that tells players to take selfie with ray.

--
Danny Kim

Pitch: Danny explored an abandoned warehouse building in Brooklyn thinking he can take some cool photos, but the entrance was magically locked by some asshat and now has to try to find his way out. Danny has to explore the area breaking down doors in order to find an exit.

task board: (1) Make script action to break down doors. (2) Build floor plan (3) animate(?) kicking action

User Stories:

- LEARN: Why it’s not safe to go into abandoned building to take photographs even though it seems perfectly harmless. There is more than one way to get out of a building.

- MOVE around in building. Top down view into different rooms. Watch out for holes and falling debris

- PERFORM: Special kicks that magically knock down old wooden doors. (?) A jump to get past holes. 

- RECOGNIZE: This is an abandoned building with debris and junk. The building doesn’t seem safe and you want to get out.

- ENCOUNTER: Notice the door has been locked and you can’t get out. Follow exit signs and use intuition to find an exit.   

--   
Jillian Zhong   
Jillian must get out of the subway system but some station exits have been blocked. Navigate this surreal maze by choosing whether to take a train or not as it reaches the platform and eventually reach the station with an exit.   

>LEARN about the confusing maze-like nature of the subway system:  
- environment - nearly identical trains and stations
- minimal markers of place in maze   

>MOVE with first person walking:   
- adjust physics material and camera so controls feel like walking
- make controls better (have direction camera is pointing be forward direction of player)   

>PERFORM:   
- implement button to get on train (action will only work if train at platform)
- getting on train leads to next station   

>RECOGNIZE single platform subway station:   
- make train car, columns, pipes, exit stairs, bench/trashcan/information boards (stuff on platform) in Maya
- implement effect of infinitely long platform (place objects strategically and use triggers)   

>ENCOUNTER problem of getting out of subway system by navigating “maze”:   
- design maze and code elements of each station (# of trains for each side of platform = branches in maze)
- start and end stations have exit stairs
- clues to warn player if they are way off track/been to a station before ???   


-- Jun Ma
>Pitch:
- The player is in a messed up sub-way car, people are blocking the door and leave some seats empty.
- The player want to get it better.
- The player fall in sleep and turns into a fairy with magical strength and can push people to some better positions.

>Taks board:
- model people sitting- won’t move
- model people standing - can be pushed
- model train environment ( the room, seats, door)
- model main character (fairy), and build a particle system for the main character.

>User stories:
- I want to learn what is bad behavior in the sub-way train.
- I want to change the people’s behavior in the sub-way train.
- I want to experience flying and moving people around. [special verb]
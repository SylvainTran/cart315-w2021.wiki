# Prototype 2 was migrated on another repos that only contains it (and the updated journal).

## Design question to test

This game is ABOUT RAISING CUBS, and one's influence over different generations.

The design hypothesis : Do PEOPLE CARE ABOUT THE CUBS THEY RAISE AND TRAIN, AND IF SO, DO THE MECHANICS ALLOW THEM TO EXPERIENCE THIS RELATIONSHIP SUCCESSFULLY?

The prototype must test that question. For it then, the scope is as follows: 
- Make the cubs prominent in the game. They are randomly generated (their stats and names).
- The player must be able to alter their statistics over time. 
- There must be a simple clock/calendar system to see the cubs progress and age.
- The player must be able to send the CUBS to fight evil forces in some way, to see the rewards of their training effort
- The player must be able to see the CUBS do something interesting in society after a certain period of time
- There must be a feedback loop of punishment and rewards: the evil forces must be able to kill the cubs or alter them in some way.
- The player must be able to compete with other towns with AI, to see the point of the game
- There must be a winning condition: a fixed length campaign, for example, a race to have the highest amount of resources / cubs with impact
- " " a lose condition: all cubs dead




## Major build iterations

Design Interests: I/O. New Unity Input. Testing with a gamepad. Not sure yet. 
A short Fable? A game with a clearer goal than 1a/1b. Training sim game with a deceptively light theme, e.g., NOT for kids, but seems like. Thought it would be funny.

## Design Diary
_10-02-2021_

Started loosely thinking about it. Too tired to do much.

_11_02_2021_

Still unsure. Got busy with other courses. Hmm... Thinking about a builder game, or a better combat game. Or a vending machine puzzle.

_12_02_2021_

Thinking about puzzles. Boolean algebra logic puzzles are convenient, but are they really interesting? I remember playing runescape and there was such a puzzle in the Draynor Manor's basement. Players walk around and activate levers (each lever can be switched to a binary on/off state.
If my computer architecture/organization class means anything, I could take any arbitrary function F(x,y,z), like F(x,y,z) = x'+yz and the solution for this function would be the puzzle's solution. Using NAND/and/or/xor gates. So lever A would be mapped to x, and one correct solution would be to leave it switched off (x'). Lever B (y) and lever C (z) would both have to be switched on (yz) to represent a solution. But then either A OFF or BC ON would work. So that could represent a flexible option (maybe mapped to a flexible narrative choice system?) for we have two solutions, or that would cause confusion. So maybe we could focus on AND conditions which would make sense, but it would be needed to check if any other equal combination exist and could throw off the puzzle. A simpler approach is to simply decide which levers represent solutions, but I think this digital logic design approach is probably used in real games to some extent due to its usefulness.

However, from my own experience playing those puzzles, it wasn't so interesting to walk around and activate levers by trial and error, which is the default (and often less costly) iterative problem-solving approach.

On the other hand, yesterday night I started writing a terminal console prototype. It was loosely based on old console games. The player gets paid a salary for training their skills/spells as a wizard in a little town. They um... just train their skills indefinitely. 
But what if one could tell a parable/fable? I have the image of an old wizard and a spoiled brat princess. It's probably some loose association from the book "The Name of the Wind" by Patrick Rothfuss that I've read a long time ago. 

If I took the idea of mapping boolean logic levers with narrative choices, this would cause a problem. First, narrative puzzles aren't probably as clear cut in terms of right and wrong. They're hard to write too. It wouldn't be clear to the player that there was a solution to a dilemma unless it was explicit or they could experiment with choices. I feel this is out of scope, so I'll back track.

I'll have to try something tonight or over the weekend, as this is rapid iteration prototyping not only top-down planning! Bottom up and top down approaches, I need.

The idea of using projective stimuli from Alice in WonderLand Error was interesting. What if I could take something from there and expand? 

_13_02_2021_

After rehashing multiple ideas, I decided to start the first iteration from my terminal console version that I was toying with. So the game will be a vocation training/coach sim. Basically a bunch of drifters end up in a vocational center and you're the person in charge of them there. The player is a wizard that is able to train their students in an entertaining way.

_14_02_2021_

But what are the stakes of such a stupid game? It's like hamsters in a cage. It'd be funny to watch your trainees sit and take your training regimen and then walk off to some mission or arena and massacre each other (in a light way). Yes. That could work. It's just like sending them off... to their fate... The output/rewards? Watching them either survive or die. Whatever they become, there's a result that the player will know. Maybe they make children too, and we get the next generation. I'll try something tonight. First of all, I should decide of the representation of the game that seems intuitive.

_15-02-2021_

Focus is on creating a management game core game loop with simple rules that make sense. Based on logic and stats for this one. FX and text logs? It's like a simulation.

I wrote some code for defining character sheets. Basically, I'm trying to test the hypothesis that a mini cub farm/raising enterprise could be stimulating to a player, using only UI interactions and some waypoint AI characters moving around as a displays. 
Trying to see if a game that puts you in the role of a Momma Cub raising orphaned cubs could be interesting.

_16-02-2021_

Planning for the game.

_17-02-2021_

Studied up some Unity features I would need. The UI is a pain. Was the playtest day though, didn't get much done.

_18_02-2021_

Had to sprint other courses.

To be continued in the new PROTOTYPE 2 repos.
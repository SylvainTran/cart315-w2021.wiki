# Reflection on playtesting

_Uniformity of prototype intention and user experience_

Charles comments on user experience and level design made me reflect about the importance of thinking about the user before myself.
Certainly, my hypothesis to test was successfully checked by those prototypes (i.e., are the traps fun to explode, is the sculpture nice to interact with). However, I added details and level design that was unintended in bringing confusion, because I was thinking that the prototype would be incomplete without these details. But that backfired. So, next time, I'll just be sure that it's absolutely clear what I want to test and where I want the player to be led. Just make sure the signs and feedbacks are there, is an absolute minimum, and avoid adding partial mechanisms.

_Github issues feedback_

Lots of comments on the need for clearer feedback and signs for controls. The tutorials, man. I better start making prototypes that don't require a lot of handholding! It's clear to me that people are very different in their approach: some are intuitive, some are sensitive. For example, a tester said they tried every button but wasn't sure it was the right thing to do, the other just quit trying because there were no indications. How to please everyone at the same time.

_Design Momentum_

I also got the opportunity to check my rapid prototyping capabilities. From these three first projects, it took me an average of 2-3 days to settle down on a concept at a very rough stage where I could start iterating code in the editor. It also depends on design "momentum"; for 1a, there was a bridged opportunity from exercise 3 that I could see and take. Then, I happened to nail the concept for the traps (1b) quickly enough to avoid being confused for the remainder of the week.

There seems to be a stage in the prototyping phase where, in the grit and fire of the process, one feels like they can recognize the form or true shape of the game. It is then that everything seems to flow more easily and that one can feel the excitement "snowball". One must seize that snowballing opportunity and put down something immediately in the code or art before it is lost. The "attraction" from after that point in the project is immediately palpable: one generally starts to feel enthusiastic and to like the project a whole more if the snowballing momentum was seized and acted upon. On the week or so after, everything done before seems idiotic and abstract, but one still gains a "bird's view" over it.

_Lock outs and Laziness_

Just make sure level design lock outs aren't there. Those are moments that "break" the game flow. I need to check out that laziness already!

_Emotions and Idiosyncrasy_

I genuinely think nobody got the innuendos that I deliberately put in the atmosphere / setting of the two games. It seems my own references are not as clear as I intended, or my art sucks. Or maybe playtesting is too fast to notice deep philosophical meaning. But anyways, I need to find a way to improve from here, in terms of communicating certain ideas through my games.

# Playtesting notes
1b:
I noted Charles' comments about the user experience and the general confusion. 
My intention was to test the general mechanic, but I probably added too much "sandbox level design" which made
the tester unsure of what the objective(s) were. But that was highly informative, in the end.
I need to make sure instructions are crystal clear and there are no "lock-outs", i.e., cases where the player did not do
something I had intended, and they can't test something out anymore in the next scene. Since I'm using scenes that do not allow
the player to go back to the previous one, and that the subsequent scenes are dependent on them, this is a problem. Anyways, nearly every tester agreed that the trap mechanic was satisfying to put and explode NPCs with, which was the main hypothesis to test.

Most people didn't get any meaning or express it in their feedback, other than the immediate impressions. Most people loved the feedback from the traps, and wanted to see more of these. Lack of context was often raised, for the story. 
Good ideas about using NPCs to provide tutorials and guidance.

1a:
I'll just remove the continue button and make it so that the user's actions control the scene, and avoid the "idea scene" lockout by providing a reset mechanism. Charles thought the sculpture interaction was interesting, like the other user testers, so maybe there's something there as well. Okay, cool.

People liked the storytelling and aesthetics. A lot of people didn't get that there was no true ending, that it was meant (in some way) to provoke reflection on infinite loops.

## Major build iterations
- (1): Alice in Wonderland Error (Silhouette-Narrative-Physics Art)
- (2): Goblin Nobles Laying Traps (Lure dumb animals or monsters into traps. Satisfactory competition to rule out who is the best at dying (commentary on Three Musketeers' death-laughing heroes by Alexandre Dumas, Ars Moriendi (the art of dying well), and the idea of "elitist suicidal glory" taken from its absurd, but meaningful facet). 
- (3): California Zombie Lover (Go-Fetch-The-Stick game. Train a dumb monster to recognize an object, and use the monster's abilities to escape dangerous situations indirectly - Indirection)

Design questions/interests/focus: How do physics-based game mechanics interact with narrative and/or story in 3D games in the experience of the player? 

Interests: Exploring I/O in the prototype. Inputs first. Packaging "value in the theme/form of the product.". Naming the game more interestingly than it actually is. 80's games excitement and personalization. Indirection and flexibility in game mechanics.

## Design Diary
_03-02-2021_

I've begun brainstorming about ideas for the first prototype. The first iteration was simply to recuperate small physics-based behaviours from the class exercise 2 and 3. The first outcome of that is _Alice In Wonderland Error_. 

_Experimental failures_

I first began the task by wondering how I could make the scene more iterative. Stubborn as I am with grasping the technicality of the form, I first tried to write a routine to rotate the camera around the sculpture, as the scene first began as a simple sculpture to look at. I first attempted something dirty, which failed, then I researched about known solutions to this well-known problem. I found that the problem was elegantly solved using an "arcball", something that the Graphics User Interaction group had invented and implemented all the way back in 92-93'. The given link from the stack overflow led to a wikipage on OpenGL, with the code snippet and description of the arcball technique shown for a 2D problem. I could not understand how to implement the arcball by looking at the figure and reading the description, but I could see the general idea and the C++ code I managed to almost get it working. I also had an intuition from a series of Youtube videos on game developer maths from user Jorge, so I tried a spin on the problem using euler rotations on axes. While it did not work at first, putting a call to "lookAt" gave a satisfactory effect, although the speed could not be controlled easily using this approach. In the end, I put away the arcball as I did not understand it completely yet, but I knew I had to come back to it eventually (with a lighter framework than Unity). Simultaneously, I decided to add a simple rotation script on each part of the sculpture (comprised of layers of scaled cubes), making a rotating sculpture. That was simple enough and created an interesting effect, but as I looked back, I realized that I didn't desire or need either to rotate the view, or to see an automatic rotation occur. It didn't feel satisfying to me.

_Desperation and Interaction_

I decided to try something a bit weird. I momentarily felt frustrated that I was trying to implement something that wasn't necessary, and after reading Crawford's Art of Computer Game Design, convinced myself that I could try something more artistic in advancing the desired impression of a project. I couldn't find the time to write the arcball code yet (without just copy pasting code from a tutorial, as I wanted to understand what I'm doing), and the rotation was not satisfying, so I wondered, what if the sculpture looked like a person, without looking quite literally like a person? So I tweaked the only directional light's color to a pure black over the scene, creating an effect of a silhouette or shadow on my sculpture's shape. The sculpture immediately lost its layered details, but gave place to another entity, more gestalt and "voluptuous" than it was with ordinary rendering. After all, it did look pretty bad to start with, so why not hide that? I liked the effect, so I decided to experiment with changing camera's clear flag to Solid Color and changing the background property to a solid fill as well, contrasting the black silhouette of the sculpture with a strong primary color. I also applied a culling mask on the layer imposed on the character, making it avoid the "lighting death". The overall effect on the scene resulting from changing the directional light and the camera's clear flag was that of a "poster-like" advertisement, and this impression on me immediately created the momentum that I needed: with this feeling, I could make a series of silhouette impressions and create a narrative based on that. Moreover, instead of a boring rotating sculpture, I could have the user influence the shape of the black silhouette (that was the prominent stimuli in the scene) by clicking on it directly and generating a physics-based behaviour. Much more satisfying. And why not use that effect to "illustrate/support/prime" a story? I could see this occuring, so I quickly added a spring joint behaviour to the sculpture, affixed an invisible column to handle the spring. Wow: I liked the effect. I experimented with more player interactions (the user became a player at this stage): What if I gave the choice of "Truth" and "Lie" (represented by buttons) to the player in one scene, against what the narrator was describing? At first this seemed like a good idea, then I found that it took away from the main goal of the experience, which was to evoke story  moments through the physics of a silhouette (shadow art). I decided to remove that part, and focus on the physical interaction. I also toyed around with the placement of the typography, and experimented with adding multiple copies of the same sculpture (representing other people than Alice, which as this point was to be the main character of the experience).

_Result_
 
At a high level, the experience so far is a sequence of scenes containing a silhouette of a sculptural form (often an abstract biomorphic shape) displayed and arranged in union with some thematic or meaningful narrative. At a lower of level, the user clicks on the sculpture by the means of a OnMouseDown(args) event listener on the sculpture which immediately invokes Physics.AddRelativeForce(args). The sculpture contains a spring joint which is connected to an invisible, rigidbody-constrained column inside the sculpture. The combined effect of the AddRelativeForce and the sprint joint is that of a moving silhouette, somehow moving on its own accord, triggered by the user but flowing semi-autonomously as well due to the spring joint. It is easy to change the constraints of the rigidbody on the column, creating variations of chaotic or soothing motions of the sculpture, akin to leading a dance. The second sequence of interactions consists of mapping those silhouette motions to a semantic meaning. The stimulus for the semantic meaning is a typography describing a story. The story of Alice in Wonderland was taken as a first point of anchor. After that, I experimented with making it a short fable. The mapping of each scene to its narrative stimulus was taken to be sometimes abstract, sometimes literal. For example, in one scene describing Alice as a girl "who is not interested in being like the others", the user can see Alice represented as the main sculpture (centered, put on front stage), with other sculptures set around her in tiled pattern, seen from the front of a 3D perspective (two vanishing points were used on the horizon). The mapping that occurs in this scene is that only Alice's silhouette can be triggered physically, whereas other sculptures are static and unresponsive to a user's click, thereby mechanically supporting the narratively described idea of a girl "who is not interested in being like others". Other scenes flow from the same sort of concept. Another scene uses a spatial metaphor to describe working towards one's goals from having childhood aspirations by simulating a 2D platformer control (I clamped the z-axis to 0) and having Alice be represented as a third person character. In that scene in particular, the narrative is that if she "piled up enough books", she could someday reach the surface of Mars -- a ridiculous but fable-like idea that I liked. The player controlled Alice cannot literally reach the 2D Sphere attached to a connection joint at the top of the scene, but she can if she jumps on a series of spheres in her attempt. The meaning is continued in the next scene, where the user can click on the ground and instantiate books infinitely to symbolize the persistence of her attempts. Spheres roll by to represent the "years rolling by". And so scenes are easily created using a combination of primitive shapes, and physics behaviour components. And so forth. I decided to end Alice in Wonderland Error at this stage, to pursue another idea completely tomorrow.

Design questions to explore:
(1) Does it feel satisfying to click on the sculptures? What is the experience like to watch it?
(2) Does the game feel too sequential? Is there a lost character to transitioning between scenes at will with the continue button? Should scene change be intrinsic to gameplay feedback?
(3) Are you drawn in/curious about the story after the final scene of this prototype?
(4) Which was your favorite scene/mechanic?

_04-02-2021_

_Desired Mechanic: Traps_

I woke up at 9:00 thinking about goblins laying traps. I had also dreamed of being chased by a particularly savage zombie and canoeing my way out to safety in a river-bordered foreign town, jumping on building roofs and hiding in public mall toilets. The zombie never found me. So, back to traps: the idea came from remembering fondly about my time spent on Ragnarok Online and Tree of Savior with my best friend, my sister and her boyfriend at the time. I remember how fun it is to lay traps around and lure imbecile monsters into them to their death as part of a teamwork effort. The experienced reaped from mass-murdering game monsters in this way was so satisfying, and the strategy was a popular one called "making trains". One would walk around in a map populated with many melee (this wouldn't work obviously on monsters capable of ranged attacks) monsters and lure them to one spot. An accomplice would be lying in wait there, ready to cast a major area-of-effect spell or technique on the inbound train (monsters had no collision with each other, so 50 monsters could have the same x,y location). The satisfaction ensuing was immense, and the rewards were many. This approach was not only more efficient in terms of experience per hour, but it was also lucrative and relatively safe. But I also had the experience of simply solo-ing difficult to beat monsters in this way. As a hunter in RO, I would lay claymore traps to explode monsters, and as a sapper in ToS, I would lay punji stakes to do the same. The interesting thing about _traps_ in the context of video games, is its rich metaphorical embodiment. A "trap", defined in this case as a mechanical device to paralyze or incapacitate a living being, is many things at once: it is a mechanically designed intention, mechanical cleverness, physical danger, indirect influence, "omnipresence", trickery, surprise, satisfaction, and panic. It is then generally an effective device to generate excitement in gameplay. However, _traps_ are often overlooked in favor of direct combat, often owing to a general need to plan ahead (requiring mental energy expenditure), a lack of knowledge of how to implement them effectively, a sense of "ineffectiveness" in terms of damage per second (DPS), the general sense that the outcome may be a gamble, and simply the lower cost-effectiveness of the strategy itself, compared to more satisfying solutions to murder monsters (bash them to death). What if we designed a game that made traps prominent? A related cousin are Tower turret games (Plants vs Zombies) and RTS mechanics involving stationary defenses (shooting turrets). But the sense is that _traps_ could be focused as a way to explore the human condition -- unreserved fatality, doom but also human ingenuity.

_Traps, Goblins, Aristocrats, Musketeers, Ars Moriendi, Monsters, and Turn-Based Phases_

I decided to start with experimenting with the most direct interface or window to the game first, which is what camera perspective to pick. 3D is good for spatial immersion, something that I haven't seen a whole lot used with _trap_ games I personally played. The focus is on layering down a functional 3Cs, with a high focus on trap-laying player inputs and satisfying visual feedback. Let's just make a game where you can walk around, lay traps on the ground, and see monsters chase you and be capable of being lured into traps to their explosive death. As I set out to do this and procrastinate about actually coding in the soul-sucking Unity editor, I consciously enumerate two major design questions to test:
(1) Concerning traps, what would be more interesting to the player: the experience of trapping a large, powerful foe (e.g., a bear) with only underhanded cleverness and tactics (traps), or the absurd and funny experience of being a "suicidal noble goblin" desiring to fight only in the most elite way (traps), often leading to undesirable physical circumstances (often to the point of imminent, glorious death, but somehow, SOMEHOW making it alive to prove injurious competitors (also nobles, or maybe common bastards) wrong)?
(2) How much importance to actually give to traps in the gameplay loop? And how to segment the trapping phase? One way is that players spend 33% of the time planning and laying down traps (with a time constraint) around a map, and 33% they try to survive an ensuing oneslaught, and 33% they get rewarded/expand for doing the previous 66% right. Another question is: how to view trap initially? Should it be literally about the viciousness of traps, in a stealth game, or to reverse the idea of a hidden trap into open-air (an absurd and counterintuitive notion is to lay out traps in open air for foes to see plainly, but this still works in the end) to some contextual gameplay end?


_05-02-2021_

I didn't have time to touch the prototype today due to other courses.

_06-02-2021-17:00_

I finally had some time to work on Nobles Laying Traps. I wanted to start with a clean base, and recuperate what worked with 1a: fast, easy to tune design levers such as objects with colliders, etc. But first I imported a few assets that would be required for the 3Cs. At a high level, the focus of this sprint is to just have a character walk around and lay traps. At a low level, this means a character with inputs for the keyboard or gamepad to move on a surface and a mouse to control camera in 3D perspective. Later, I will learn the mathematics required to implement these myself, but for now, I just went with Unity's gifts since I'm running out of time in the planning. 
A simple raycast from the camera to instantiate a game object on the ground (it has a tag) will allow the player to create traps. The traps are game objects that have a box collider on them (Is Trigger type). Upon collision with a monster game object, it will destroy itself, trigger an explosion FX, and play a sound effect, as well as shake the camera of the player in a radius of 10 units (decrease shake by distance). There is no clear objectives for this feature yet, other than blowing up monsters.
The monsters themselves will be equipped with a Chase algorithm that will pursue and track the player's grandmother by default. The player's grandmother sits inside a house, trying to sleep or do various chores. The monsters will change targets and go after the player if close enough. They are only able to melee. The player's health is defined as a function of level * difficultyfactor + 100. 

... At this point, it's hard to see how this won't become a game with very conventional gameplay.

Another idea came to mind as I was working on this. Coming back to the original theme for this, I was wondering if making the player blowing himself up wouldn't be a cooler concept. Or what if your goal was to kidnap people, bind them, and put them somewhere dangerous instead of traps? With every day, the sheriff (you) would have to walk into town and pick an unfortunate chap and sacrifice them to the zombie hordes outside of town. This would appease the horde, but only for another day. You would have to find a way to clone people or grow your town and keep it like that for as long as possible...

I managed to finish this iteration successfully, where the player can lay claymore traps on the floor and explode monsters with it. With visual FX, sound effects, and force physics it really is satisfying to blow up things. But obviously, it feels like this on its own is not a concept yet (it isn't). I started plotting some rules in the main script. Will have to test those soon. I think adding a ridiculous amount of polish on things like experience gained and big damage numbers or some quirky gimmick can bring something, although it may feel conventional.

For now, a design question to test is: how does it feel to blow monsters up?

_07-02-2021_

Thought of the day: Maybe traps ARE a metaphor. Does the feeling of being trap inspire anything interesting at all right now?
No. But... polar bears in narrow corridors. Oh shit factor is potent there. Will have to mull on it. Did not have time to work on the
prototype due to another course.

_08-02-2021_

Today, I aim to finish the first variation of this idea.
Something simple and stupid: Have monsters have their own name above their heads and a little story "I have a family...". When you blow them up, they say something like, "I had a family!" and then die. Does that make the player think about the consequences of their actions?

Two paths ahead: 
- Player is a sheriff of authority. Walks into a little town where little npcs live. Each day he must pick someone new to sacrifice.
- The player can then bring the sacrificed person to the offering spot, and watch as zombies zone in on the person. Then, can self-detonate.
- This will guarantee a safe day to pass.
- Otherwise if no sacrifices are chosen, must survive with conventional traps. Six corridors into town. Six ways to lead the town into destruction. 

- Your job is to place traps. The currency are traps. You grow traps on a farm.

I guess those could merge together.

Another set of rules:
- In the town you serve as a sheriff, there are impostors, innocents and helpers. Sacrificing the right villager will reward you / boost you in some way / increase chances of survival. Sacrificing the wrong person is no good.
- How does this tie up with the idea of noble goblins?
- This is how the Goblin Society has always worked, and nobody knows where the horde came from so it's the only life they have accepted.
- Can investigate the source of the horde if able to play successfully. Also if find the impostors, can help investigate the source.
Game plays in two phases: 
- In the first phase, walk around town as the sheriff, tag people you think are suspicious.

I noticed that the monsters chasing the players also look like they could be followers. What if you shepherded them to safety (the town in question) every day, like a nomadic tribe? The design question could be, do you feel responsible for your followers? Commentary on social media followers. "Who are your true friends?" experience. This idea led to a very different type of game where one watches a person amass followers and decide to do certain things for their approval or else. Putting a handheld camera that sways really drives that "reality show effect". In the end, it's a completely different game than the one with the set of rules listed, with its own direction completely. How am I supposed to choose?

Variant ideas/Tuning levers:
- Different traps, including peacemaking or follower-gathering ones?
- Different enemy responses to traps (stagger, no stagger, fly, etc., chatty)
- Different levers/door actions
- Cooperative / player switching trap game? Unique traps per player?
- Put the followers in safe places?

- Pure zoning on the trap idea. "Noble Laying Traps Quest"

- Day 1-7 events?
Fluff:
- Big Damage texts

At the end of today, I managed to implement a lever mechanism that allows enemies to pass through an area that was previously blocked. It uses a bit masking method, setting area masks for the navmesh agent at runtime using areaMask = value. With this and a simple input handler on a collider-enabled object, one can trigger areas to open-close interactively. In conjunction with the traps ideas, and possibly character switching, this could be fun. I just feel that the whole sheriff idea has potential but it is beyond the scope that I set for this prototype, for sure. So, it would be best to focus on the element of the trap and finding that experience that I want with it: The feeling of being a badass trapper?

_09-02-2021_

I was playing around with probuilder and dragged in the standard assets water prefab. It looked like my level had been flooded and that the original room where the player started the game was like a half-sunken boat. The question came to mind, "Would you save your social media followers if your house was flooded and drifting to sea?" The player could drop explosive traps to prevent unwanted followers to come in and add weight to the sinking ship. The related metaphor to this extreme situation is about bridging distances (a floating house ship, on the sea) across different islands and inviting people in a very delicate balance. What meaningful impact does one have if one has direct control to others' survival? Not sure this constitutes an intervention of the dumbest order. But well, I don't know.

_Rereading older entries_

There is a synthesis about my ideas that seem to form up from common threads: the idea of sacrifice (originally I saw the player attaching people to totem poles and being eaten by zombies to save a village from the same fate) now comes in the form of sacrificing who gets to stay in your house during this massive flood. The idea that each person's weight is such an important factor (let's just pretend the boarding is very thin and light) to stay balanced on sea is connected to a previous idea about the implicit social distance between followers and a person of social fame. Now that every person regains their meaningful weight (literally), one's conscientiousness of one's own relationships become more flagrant. A very simple lever activation mechanism is literally one's modus operandi to decide about the weight of that individual importance. For the player to have to choose who gets to live is a matter of balance, one that I'm unsure yet. But so far, the picture is a flooding house ship, people outside your house ship begging to get in, and the realization that not everyone can get in. The feeling of being trapped, and the traps themselves are brought up in this situation. Although it's unclear how the trap mechanism comes up meaningfully in this version of the game, which is more thematic and philosophical but less "arcade-gamey". 

_Reversal_

What if you were _trapped_ inside a half-sunken, flooded house with your social media followers? Adding name tags above these follower capsules does have an effect. This brings me back to psychology college days with Alan Fiske's four fundamental social relationship theory, on which I wrote part of my honor's thesis on. A relational model of can be used in this game to investigate / bring out this amazing and yet strange phenomenon of walking around strangers and people we know. Ascribed in a dire, extreme situation like this game presents currently, it brings forth those ideas further. Task-oriented/service-oriented relationships that may be purely impersonal but necessary in society suddenly take on a different valence. Let's explore a bit further...

- Synthesis: Traps have to be satisfying to watch explode. This is sufficient to motivate players to get in the game loop.
- The game loop: Buy satisfying traps with Fame. Get fame by managing social media accounts. Manage these by pressing levers on and off to intake and outtake followers. But if too many followers get inside the house, the house sinks faster and may end the game (there are still traps left to buy).
- Water level rises with the sinking rate. Player dead when 100% height rate.
- ???

Design question: Is buying more traps rewarding enough to keep on trying to manage the social media lever/accounts? Should I call these followers something else than followers? [Edit]: See home wiki page instead. This is obsolete stuff.
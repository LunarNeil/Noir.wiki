The game is not entirely about detectives and mysteries, but before the player can fulfill any of their [[Needs|Maslow's Hierarchy of Gaming Needs]] they are going to have to figure out where they should go, what they should be looking for, and who they can trust.  It is also really important to the story that the player learn about what is going on out there, as dirty deeds and double-crosses feature heavily into the several genres that the game is based on.

One of the biggest selling points for our players is that we're going to actually given them a chance to do some detective work without the game holding their hand the entire way.  There is zero reason for a player to find every clue, especially if they can still solve the mystery with only one fifth of the available clues.  By the law of averages we're going to have different people find different clues and follow them up different ways.  By scattering the world with fair but not-telegraphed clues, not automatically connecting the dots for the players, and not automatically steering them where we want them to go, people will feel much more clever and way more like a detective.  Harder, shorter episodes are the way to go.

The way you discover this hidden information is by using the **Investigation and Clue Research** mechanics.

##_Investigation_
The main reason players want to investigate an area, interrogate an individual, or just snoop around is to collect [[Clues]] about a mystery you're running down. Clues are little hints about the things out there that you can discover, but usually not the things themselves.  Big important things are rarely going to be conventional clues.  Clues can be thought of as molecular building blocks of a larger and more complex plot element, something which the clue article itself will go into more depth about.

> **_Developer Note:_**

> _"Many games yield to the temptation to include a special 'Investigation Mode' that reveals important information, or a single scanner device that is used to investigate scenes for you, or they just resort to the relative inanity of forcing players to rub inventory items on each other in their pockets to unlock secrets.  Our goal should be for investigations to be as seamless with the game world as possible, so that players naturally collect and research clues as a fun (not grudgingly enforced) part of the core experience."_

Clues will always have an associated physical object that the player can pin to the [[Clue Board]].  These physical objects help players visually comprehend all the (relatively) important clues they have collected, and they are used in the Clue Research mini-game to uncover subsequent clues, giving the player the information they need to solve complex mysteries.

When the clue is something smallish and obviously important, like a medallion or a car key, then that is what the player gets to move around.  If the clue is something large or abstract, like a car or set of footprints, the physical object can be a photograph.  Sometimes the clue will just be something the player can deduce from conversations or the discrepancies between other clues, and then the physical object can be a page of your investigator's notebook ripped out.

This leads us to a very obvious set of investigatory tools and methods:

* **Searches** - Looking around with your eyes and picking up obvious clues is the best way to find the most important pieces of evidence.  Players can feel confident that we will never hide the most crucial evidence in a sneaky way, so doing a simple (but thorough) physical search of the area will let you find all the big and obvious stuff, like those car keys or the medallion mentioned above.  Sometimes this evidence would just be lying out on the ground or somewhere incredibly obvious, other times it may be in a drawer under a some papers or in a box or something.  Finding the clues should not be a puzzle, but applying them will be.

* **Photography** - Taking pictures of a crime scene can help you record important details, and it gives the players a fun device (a flash-bulb camera) to use for investigation and other game interaction.  We can be sneakier with specific photo evidence than with physical evidence because standard police procedure is to photograph the entire scene, and they should know that we will expect them to take a lot of photos of "weird scenes" and then look at them later.  Because we never require players to find the solution before we present a problem, things like photo evidence allow us to throw a lot of stuff at the player that just flies under the radar until they know to go and look for it.  We can do this fairly via photos, because the player can just check their photos to see the clue once they know what it would look like.

* **Interrogation** - Talking to witnesses, police officers, and the other main cast members are all good ways of getting information.  Players know this, and will have no trouble understanding the mechanics of dialog investigation.  Most of the time this will just be a conversation, but if the player is shaking someone down for information it will still follow the same kind of format.  The information you get from this can be recorded in your notebook, and those notebook pages can be ripped out and used as a physical object on the [[Clue Board]].  We can either do this as a parser function (typing keywords into the notepad, or using the notepad as a little text editor for the player's use) or we can do it automatically for them.  Doing it automatically is a bit lamer, so if we do it that way we should allow the players some control over what notes they take and what they do not.

* **Research** - These three methods cover nearly all of clue generation, but not entirely all of them.  Clue Research can generate new clues as well as connect the clues you already have.  This process can be seen as a form of "refinement," where confusing clues are broken down into simpler components or unclear points of data are merged together to create a coherent picture.

Once this process is completed, everything will be clear and a completed puzzle will reveal nearly everything you need to know.  All that's left is to go to the last place and do the final puzzle, confront the wrongdoer, or find the hidden thing you've been looking for.  Mysteries are often central to the stories in Noir, but not always the last thing you do to complete a chapter.

##_Clue Research_
Once the player has amassed a number of clues they can begin to research them, a process which will help determine what about the clue is valuable (if anything) and how it relates to other clues.  In fact, the main way that clues help your investigation is by helping to demonstrate connections between one thing and another.  If you find a scrap of cloth at a scene, and find the ripped shirt it came from later, you can draw a connection and begin to actually get somewhere.

This process of researching clues and drawing connections between them is done from the [[Research Room]] in the [[Detective Apartment]].

> **_Developer Note:_**

> _"The simple way to explain the process of drawing connections is to say that it will look like one of those big crazy walls with pinned-up clippings and red string that you see in movies about people who've lost their minds.  Each of your clues is a physical thing once you get it: a picture of a suspect, a page from your notebook, a strange medallion you recovered.  You can stick these on the big wall to try to organize the data, and the more clues you have the more it looks like you are a paranoid investigating a conspiracy, which you are.  By placing clues on the board and connecting the clues to other clues you create a web of correlations (and of string, naturally) that reveals the hidden truths hiding just below the surface."_

Some clues are obscure and hard to understand, so you need to "identify" them before you can draw sensible connections to other clues.  In the Research Room are several "Tools" for researching clues, though the tools are really just mundane resources: Books, Maps, Chalkboard and Corkboard.  Each of these have a specific purpose for turning an unquantified clue into a narrowed-down piece of evidence:

* **Books** allow players to cross-reference data with an authoritative source.  The books can also be read for fun, like in an Elder Scrolls game, but the main service they provide is supplementary data.  For example, if you find a strange plant at a crime scene and need to identify it, a book on Plants of France could identify what it is and possibly reveal some special relevance.

* **Maps** allow players to reference the location of events, where clues were found, or just to figure out locations for their own sake.  This can establish a pattern to pinpoint the source of some activity and help narrow down the locations of further investigations.  

* **Chalkboard** gives you a place to write down data, formulae, or enigmatic codes that need to be deciphered.  The chalkboard can be used in a freeform way or in an "auto-add" way, much like your notepad, and data from your notepad can be transferred to the chalkboard and "worked on" to examine further.  

* **Corkboard** is a place to pin clues and draw connections between them, pretty much the last (and most important) step in researching a clue.  It is also called the [[Clue Board]].  Once you have figured out what your clue is, and what the important bits of it are, you can take the little note (or photo, or piece of physical evidence) and pin it to the board.  Where you pin it is (usually) unimportant because that's only for your benefit, what you do need to do is connect the pieces of evidence together with string.  This not only communicates to the game that you know how they connect, but it creates a visually striking set of connections between the evidence.  It also makes you look like a crazy person, which is half the point.

To "relate" one clue to another requires the player to use one of their [[Research Tools]] to compare clues to other clues and to relevant research materials.  The result is a piece of **Evidence** that explicitly lays out a tremendously important bit of information (a clear piece of a larger puzzle) or a **Mystery** that leaves an open question that itself can be Investigated to yield more clues.

Once all the important evidence is collected and all the "pieces of the puzzle" fit together, the player will be given a completed picture of what they were investigating.  This is always done with multiple characters present, to allow for a Holmes and Watson dialogue that allows the evidence and revelation to be fully explained.


***
_[[Return to Front Page|https://github.com/LunarNeil/Noir/wiki]]_
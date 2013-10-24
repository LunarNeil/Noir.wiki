The controls should be designed to be as simple as possible. The player is going to be doing complex tasks, so the simplest possible interface and input schema is going to make them the happiest.

=== Moving Around ===
Moving around will be done with the QWES keys, running with Shift, jumping with SPACE bar, crouching with the C key, standard for things like shooters. Q and E are for right and left, W and S are for up and down, the rest are obvious. That's essentially all you need for movement.

If we want to be really clever we make Shift and a direction start running that direction, but if you have your gun or an item like the flashlight out at the same time you'd be able to turn a bit and fire behind you by pressing the opposite direction and firing. 

=== Note about Sight ===
Directional sight in a sidescroller is hard, so we should rubber-band the camera to put the character at end of their view window. So if they're looking left, they're 75% of the way to the right side of the screen, with the view rightwards of them blurry.

=== Opening Doors, Talking to People, Activating Devices ===
Lots of things get stuck with the same key as use or grab and that sucks. Interacting is not the same as item grabbing, or item using, it should be the activation of a landscape thing or entering into dialogue. We'll make sure we don't stick people so close together or so close to doors that we need to worry about interaction confusion. Enter would be a great button for interacting. It would work for standard writing layout as well as a numpad layout. For complex actions that need secondary input, enter and a direction would be the appropriate way to handle it.

=== Searching, Grabbing Items ===
Doesn't really matter, but A could be a good option for this. Ideally, pressing A would start Grab View, where nabbale items appear with a halo around them and your character puts their hands in their pockets and seems to be looking around or something. We could lock the character in place, but I'd rather not. I have no problem with making them unable to climb while grabbing though, so we can sacrifice Up and Down while in grab mode. So press A to activate Grab More then W and S to cycle through options, starting with the item nearest to you.

Rifling through containers just requires moving a bit closer while in grab mode, then it will show a floating icon of a drawer or something over the object with the item there. This keeps us from having to have everyone click on everything. Sure, they can just walk along searching everything, but I'd rather they stay in grab mode and scan objects than go around clicking everything, especially if we have too many odd objects for people to care about or be able to tell which is valuable before they know what it is. Better yet with a limited inventory.

=== Inventory Management ===
This is a big topic, so see the [[Items and Inventory]] section for more. But basically, press I and your inventory pops up. Here you have inventory tetris grid to play, and on the right side is a series of slots (possibly 6 and styled like a revolver's chamber, possibly more and styled like a rotary phone) where you can drag an inventory item to and assign it a slot. Press tab and open the rondel, spin it until you get the one you want, and then you've got the item selected.

=== Item Use ===
This is a big topic, so see the [[Items and Inventory]] section for more. Using items should be an easy button to reach. I'd say the |\ key above Enter, or the + key near Enter on the numpad. That way people can run and walk easily, pull out their gun quickly, crouch and fire a few rounds without messing up their hands, and then mash Enter to barge through a door on an escape. Managing all that at once is not so bad and would be more interesting than a single context menu for all items which would end up causing people no end of distress. People should be able to open doors with guns out.

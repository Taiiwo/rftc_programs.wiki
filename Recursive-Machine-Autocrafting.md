This program is based on the autocrafting program, but also allows for the use of multiple machines to be used in recipes. This makes for a very cheap and effective alternative to AE2 autocrafting.

How to build the base system
----------------------------
For the base system, you will need:
1. a processor with
    1. at least 3 cores (1 core for the polling loop, and then one core for each level of recursion)
    1. ram chip 8E
    1. network card
    1. crafting control screen module
1. a storage scanner (west)
1. a chest for patterns (up)
1. workstation (east)
1. crafting station
1. a programmer
1. program card

And then one node for each machine you want to add

[image of system layout]

How to add a machine
--------------------
First of all, as I know of no way of getting the number of nodes in the system within a program, you're going to have to edit the `end` parameter line (#todo) of your code to to number of nodes you have in the system starting at 0 (So, if you have 2 machines, the end parameter will be `1`). Save the program to your program card, and put it back in the processor.

Next you need to make a node, and get it hooked up to your machine. To do that, you'll need to place a chest (I find tiny chests from extra utilities 2 work the best) under the node. In the first slot of that chest, you want to place the item that you want to use to reference this machine in your machine crafting recipes. This can be any common item. I like to use items like cobblestone, dirt, etc. There needs to be at least one of these items in your system for your recipe to work, so keep that in mind.

The items that go into your machine will be placed into the top side of block above your node. The output of your recipe will be taken from the first slot of the inventory from the east side (by default, to change see line (#todo))

Lastly, you need to add the node to your network by giving the node the same channel as your other nodes (For example "craft"), and the name should be a number representing the number of nodes you now have starting at zero (Your first node will be named "0", second "1", and so on. This is required for the code to loop over your nodes). Then go over to your processor and type "net setup craft", replacing "craft" with the channel you used for your nodes. You should now see that your network has an extra node.

[example machine setup]

How to make a machine recipe
----------------------------
To mark your recipe as a machine recipe, you'll need to place the machine token item in the top left slot (By default a red rune from Quark, change on line (#todo), there needs to be one or more of these items in the storage scanner). Then, in the top middle slot, you'll need to place your node reference item (the item in the first slot of the chest under the desired node). That's it! Place it in your normal recipe chest (on top of the processor), and you're good to go!

What to do if it's not working
------------------------------
This code can be quirky, and if something goes wrong, (Like putting in an invalid recipe, not stocking your machine index item etc), then here are some steps to reset the program completely:
- reset the processor by typing "reset"
- Make sure the workbench is empty
- make sure the processor inventory(right) is empty
- make sure there's at least one of the machine recipe index items
- If an item is failing in a loop, that means that item is missing an ingredient in the storage. You don't have to cancel, just put it in and the loop will stop

Breakdown of the code
---------------------
![image of code](https://github.com/Taiiwo/rftc_programs/blob/master/images/mc_autocrafting.png?raw=true)

### craft request event handler (0, 1)
(1, 1) Lock the "craft" lock so that other crafting requests will wait at this stage
(2, 1) Gather all required items, return -1 on fail, 0 on success, and >0 if we need to craft some items first
(3, 1) if (2, 1) returns -1,
    (3, 2) unlock the processor
    (2, 2) Send the "failed" message to the crafting station and stop program
(4, 1) If (2, 1) returns >0, then wait for the required items to be made:
    (4, 0) Unlock the processor so that the required items can be processed
    (3, 0) Wait 10 ticks for the items to appear
    (2, 0) Re-lock the processor, because we might be about to start crafting again, and go to (2, 1)
(5, 1) By this point, we should have all of the ingredients for the recipe in our inventory. We need to check if it's a machine recipe so we get an instance of our machine machine indicator item
(5, 0) store the item instance in variable 1
(6, 0) Get the item value at slot 0 in the processor (remember, the processor has our ingredients in it)
(6, 1) check if the item in slot 0 returned last is the same as the machine indicator item in variable 1
    (7, 1) It's not, so continue crafting a regular item. push the items in the processor into the workbench to the east
    (8, 1) Fetch the crafted contents from the workbench into the completed item slot
    (9, 1) Unlock the processor to continue crafting
    (10, 1) Send the "completed crafting" signal to the crafting station and end the program
(6, 2) The first item in the recipe is the machine indicator item. That means the item being crafting is supposed to be crafted in a machine as opposed to a workbench, and now it's time to work out which. We're going to loop through all the nodes, so we evaluate the integer 0
(6, 3) Push that integer into variable one (we were done using it anyway)
(7, 3) and use that variable as our loop index for a loop from 0 to a constant of the number of nodes in our system.

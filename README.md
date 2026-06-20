# ProbePerspective

(Work in progress!)

In May of 2025 (so a year ago from writing this) I was working on a project where I was trying to line up each image collected by the Cassini Probe from the Cassini–Huygens mission (Note: The Cassini–Huygens mission consists of the Cassini Probe and the Huygens Lander, which was carried by the Cassini Probe until it was sent to land on the surface of Titan. I was only working with the Cassini data.) with a simulation of what it should have looked at from that perspective. My goal was to project those images onto the surfaces of the moons and rings of Saturn, automatically turning the Cassini data into surface maps, but I just. couldn't get it to line up. I chalked (Note 2: I had to look up whether this was "chock" or "chalk". I've literally never typed that out before.) this up to the SPICE Kernels or ephemeris files not being precise enough, so I put the project on hold, planning to pick it up eventually. However ☝️ yesterday Hank Green put out a video that mentioned an idea posed by Scott Manley to use SPICE Kernels to add the attitude of Artemis II to the artemistimeline.com website Hank Green put together. Which got me a bit on edge, because I really did want to finish this project, but now I have a sense that thousands of other people might be working on the same thing, but I'd hate for the work I did last year to go to waste, so here I am, trying to finish this quickly, before someone else vibe codes it. Personally, I don't want to vibe code it, since I have a particular artistic vision of what I want it to look like, and, well, I could tell immediately from the dark blue and rounded corners of Hank Green's website that that was vibe coded. But anyway, this will probably take me a couple days to put together. I'm going to liveblog that process in this README, and then, perhaps, reformat this to not be a single paragraph.

Commit one:
 - A timeline that can slide back and forth. (it's a start!) (the satisfaction of coding a thing like this and playing with it is hard to explain, and vibe coding just does not give that same feeling)

Fun fact I left my laptop charger at work so I'm borrowing a USB-C charger that doesn't work as well so I keep having to close my laptop for a while to let it charge up a bit.

Commit two:
 - Importing the positions of Cassini over time from the kernels to a csv and then into the page.

The kernels are like 12 GB so I am not uploading them to this repository. There's also some data missing from the look of the graph I have written at the end of read_cassini.py.

Commit three:
 - Added Earth and Saturn
 - Trying out ways to make the trajectory path more detailed where it matters

I don't know why Saturn's position is missing from the first few years. I'll need to add in another ephemeris file for that.

I still need to make a 3D diagram, what currently exists will just be the minimap, after some prettifying. Then, I need to somehow add in something to load in every image from the Cassini mission. I currently have 1871 images downloaded, totalling 2.3 GB, though once I compress them to just jpegs it'll be small enough for me to host on geobica.com. I'll have to do that tomorrow, once I've gotten my laptop charger...

Commit four:
 - The minimap redraws when pressing play

For some reason the Earth is jittery, which requires further investigation.

Commit five–N:
 - Images display and sync with the ellipses drawn in the widget to the left
 - A list of loaded images shows which came before and next

I haven't documented the last few because I've been busy and working on this only sporadically, but the past few changes have been designed to help with viewing individual images from the Cassini mission and see where the predicted positions of the moons were at that frame in time. I still need to rework the simulation to work in a realistic way when sliding gradually through time.

Commit N+1 (I oughta make a new way of numbering this):
 - The simulation now moves gradually, though not with perfect precision

I need it to be that the timeline shows different zoom levels, so you can see where nearby image captures are spaced temporally around where you are viewing.

Commit N+2:
 - Autorefactor
 - This one was done with an LLM to see how well that would work, though it would have a similar effect to find something like [black](https://pypi.org/project/black/) works in python but for javascript. It didn't style the code exactly how I would though, which I find rather annoying. See, I like to have my curly braces immediately after my parentheses, like ``if(true){``, which most people don't do. I'm sure I can find a way to configure that though.
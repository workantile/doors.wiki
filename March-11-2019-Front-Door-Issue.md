At some point wires on the box had been disconnected, likely because it got jostled. Dave-o spent some time diagnosing and found that the in addition to wiring trouble the strike itself had died. Here's his recap:

--------------

1) The tea box had been torn off the wall.  None of the wires connecting it to the RasPi or strike were in place.

2) I reconnected the ground (strike circuit green wire) and hot (strike circuit red wire) to the RaspPi ground and the Out (pin 15 or something?  I sorta just did a guess and check, as there was no way to damage anything by getting this part backward).  Strike circuit worked immediately (you can hear the little click of the relay when the door Rfid reader goes green)

3) Reconnected red and black door strike wires to the “power block” (the little square plastic bit you circled in the lower right of your pic).  This also took some monkeying (using a V-Ohmeter), but in the end I sorted out which were + and which -
(I’ve marked these: The two holes on the “top” of the plastic block are +.  I’ve marked the “top” by painting that side with whiteout).
(The other two holes are -.  You can use either - or + hole.  Red goes in +, black in -)

4) I heard the strike struggling to click, but it was fucked.  I monkeyed around, checked wires, did everything I could to be doubt it was fucked, but it really was, so I had to pull it.

5) Discovered that we don’t have any 8000 strikes left, only the 5200.  These are *slightly* fatter and wider.

6) Lacking a router or chisel, I used a 1" paddle drill bit to do Very Bad Things™ to the door jamb so that it would accommodate the new strike.

7) Wired everything back up, tested, confirmed function.

8) Drilled holes in the pink box, screwed it to the wall, crammed everything inside, did more testing.
There are a wide selection of FSR shapes and sizes. FSRs are very good at
detecting small changes in force, so it's not out of the question to use a
single FSR on each panel. The arrangement described below takes a bit more
work than simple single-sensor solutions, but is much less expensive and
potentially more accurate.

## Materials:
- [Long 24in FSR](https://www.adafruit.com/product/1071)
- [FSR crimp connectors (1-88997-2)](https://www.mouser.com/ProductDetail/TE-Connectivity-AMP/1-88997-2?qs=sGAEpiMZZMvlX3nhDDO4AJzgfnqEp6sIGxq6FOQj0lE%3D)
- Ethernet wire (stripped + separated) 
- Solder

## Procedure

The idea is to cut down the 24-in connector into a bunch of smaller sensors,
then crimp on new connectors to each piece. Individual sensors can be
comfortably cut to 1in pieces. Any smaller and you run the risk of not getting
the complete force range that the sensor is capable of.

![FSR Arrangement](https://github.com/smalois/HID-dancepad/blob/master/images/FSR/FSR_arrangement.png)

The order of the procedure below is important, don't try to solder directly to
the FSRs. It's also possible to buy solderless connectors, although I haven't
tested them.

**1) Decide how many sensors you want.**
- It's recommended to use 4 sensors for each panel, although the inner-most
  sensors will be the most important for most players. I used corner-mounted
  sensors because small sensors seem to be best utilized in corners.
- If you want 4 sensors in a 4 panel configuration, you'll need 16 sensors. A
  single 24in strip is more than enough for 16 sensors. For 5-panel, 20
  sensors at 1.2in each should also be okay, but any more than 5 panels will
  probably require another 24-in strip.
- I used two 24in sensors for a 9-panel configuration. I ended up with 36 1.3in
  sensors. (Only about $1/sensor!).

![splice](https://github.com/smalois/HID-dancepad/blob/master/images/FSR/1x4Sensor.jpg)

**2) Cut sensors.**
- (1) Cut a properly sized sensor from the 24in strip (about 1in). Using ordinary scissors works just fine. (It may be a good idea to cut a practice piece first).
- If you're cutting 16 sensors, it's easiest to repeatedly cut the big piece in halves
  until you have 16 sensors. Otherwise, just measure out pieces before you cut.

**3) Splice off the end of your sensor.**
- There are 3 separable layers to the FSR. The top-most substrate, the
  conducting substrate, and the adhesive cover paper. Our goal is to separate
  the top-most substrate from the lower conducting substrate.
- Insert a wedge or blade into the center of the sensor, between the upper and
  lower substrate. There's adhesive holding the two layers together, but only
  along the left and right side. 
- (2) Cut through the adhesive middle layer. Only separate the layers
  for the first quarter-inch or so. It's a soft adhesive along the edges that does NOT require
  heat to separate. Fold up the back layer.
- (3) Cut off the back layers. Do NOT cut, score, or fold the top conducting layer.
- (4) There should be enough space for the crimp connector teeth to make full contact.

![solder](https://github.com/smalois/HID-dancepad/blob/master/images/FSR/1x2Solder.jpg)

**4) Solder wires to your crimp connectors.**
- FSR datasheets tend to warn about soldering directly to the FSR because it can melt the substrate and make the sensor unusable. It's best to err on the side of caution and solder wires to the tabs before crimping them into place.
- Attach a little bit of solder to each crimp, and the accompanying wires
  separately.
- You should be able to hold the wire to the crimp connector and apply heat,
  fusing the two using the solder that's already on the wire and the connector.
  This is a fairly low-risk soldering project and should be do-able even by
  beginners. The only hard part is that the crimps are small. This is made
  easier by leaving the crimps attached to each other in a big strip and
  separating them after soldering is done. (as shown on the left side of the image above)

![wires](https://github.com/smalois/HID-dancepad/blob/master/images/FSR/2x4Crimp.jpg)
(Note that images 1-6 should actually have wires connected to the crimps at this point (as "illustrated"). Images 7 and 8 show the correct final result of one sensor and one panel, respectively.)

**5) Push through crimp connectors.**
- (2-3) With the sensor face down, and the conducting material exposed, push the
  pointy teeth of the crimp connector through the last layer of the FSR. It's
  easiest to get this started on a soft scrap wood.
- (4) Make sure the teeth are pushed through as far as possible.

**6) Bend over the teeth of the crimp connector, locking it into place.**
- (5) Start by just bending all four teeth in towards the center. The points should
  roughly align in the center.
- (6) Push a dull wedge along the center, where all the points of the teeth are
  aligned. This should bend them down uniformly.
- Do one last push directly down on every individual tooth. Put pressure on the
  bend generated in the previous step. This should bend the tips of each tooth
  back down into the top layer. (7) 

Crimping without a crimping tool won't always make nice looking crimps, but it should work just fine as long as there's reasonable contact.

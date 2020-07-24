<p float="left">
  <img src="https://github.com/smalois/HID-dancepad/blob/master/images/model/full.PNG" width="30%" />
  <img src="https://github.com/smalois/HID-dancepad/blob/master/images/irl/complete.jpg" width="30%" /> 
</p>

[Gameplay video](https://www.youtube.com/watch?v=aMF_iIyBY2s&feature=youtu.be)

# FSR Dancepad

This wiki describes a homemade dancepad design. It can be applied to any
panel arrangement: 4, 5, 9 panel, or beyond. This tutorial roughly focuses on 9
panel though.

The goal of this design is enabling high level play (ITG 18+) with a full (non-miniturized) footprint, for as little cost as possible. 

This design also doesn't require a woodshop full of tools. You can get away with simple hand tools if you're willing to work a little bit harder. I would recommend at least a soldering iron, hand saw, hand plane, power drill, scoring tool (for cutting lexan panels), and some good measuring tools/squares.

There should be enough details to recreate this design with little to no outside knowledge, but there are some preferential details omitted.

## Materials:
**Sensors:**
- [Long 24in FSR](https://www.adafruit.com/product/1071)
- [FSR crimp connectors (1-88997-2)](https://www.mouser.com/ProductDetail/TE-Connectivity-AMP/1-88997-2?qs=sGAEpiMZZMvlX3nhDDO4AJzgfnqEp6sIGxq6FOQj0lE%3D)
- Ethernet wire (stripped + separated) 
- Solder

**Frame:**
- 107.375" 2x4 
- 156" 2x2
- 40.5" by 32.59" rectangle of 1/2" plywood

**Bar:**
- Two 36" lengths of 3/4" structural pipe (threaded at both ends)
- One 19" length of 3/4" structural pipe (threaded at both ends)
- Two 90 degree threaded elbows (3/4")
- Two 3/4" threaded flanges

**Panels:**
- Nine 10.76" squares of 1/4" thick Lexan
- Nine 10.76" squares of 1/2" thick plywood

**Electronics:**
- [Teensy Board](https://www.pjrc.com/store/teensy32.html)
- Breadboard or other prototype board.
- Assortment of jumper cables or solid core wire.
- 1 resistor for each panel (1k recommended, other resistor values can be specified
  per-panel in code).
- Cheap normally-open push button. (For taring the panels).

## External Resources
- [Internet archive of Rhythm Arcade Wiki](https://web.archive.org/web/20160421201332/http://rhythmarcade.com/wiki)
- [Hackmycab](http://www.hackmycab.com/)
- [Adafruit FSR learn page](https://learn.adafruit.com/force-sensitive-resistor-fsr/using-an-fsr)
![Pad](https://github.com/smalois/HID-dancepad/blob/master/3D/screenshots/full.PNG)

# FSR Dancepad Example

This wiki describes a homemade dancepad design. It can be applied to any
panel arrangement: 4, 5, 9 panel, or beyond. This tutorial roughly focuses on 9
panel though.

There should be enough details to recreate this design with little to no outside knowledge, but there are some preferential details omitted.

## Materials:
**Sensors:**
- [Long 24in FSR](https://www.adafruit.com/product/1071)
- [FSR crimp connectors (1-88997-2)](https://www.mouser.com/ProductDetail/TE-Connectivity-AMP/1-88997-2?qs=sGAEpiMZZMvlX3nhDDO4AJzgfnqEp6sIGxq6FOQj0lE%3D)
- Ethernet wire (stripped + separated) 
- Solder

**Frame:**
- 22ft 2x4, cut to eight 33in boards.

**Panels:**
- Nine 10.76" squares of 1/4" thick Lexan
- Nine 10.76" squares of 1/2" thick plywood

**Electronics:**
- [Teensy Board](https://www.pjrc.com/store/teensy32.html)
- Breadboard or other prototype board.
- Assortment of jumper cables or solid core wire.
- 1 resistor for each panel (10k recommended, other resistor values can be specified
  per-panel in code).
- Cheap normally-open push button. (For taring the panels).

## External Resources
- [Internet archive of Rhythm Arcade Wiki](https://web.archive.org/web/20160421201332/http://rhythmarcade.com/wiki)
- [Hackmycab](http://www.hackmycab.com/)
- [Adafruit FSR learn page](https://learn.adafruit.com/force-sensitive-resistor-fsr/using-an-fsr)
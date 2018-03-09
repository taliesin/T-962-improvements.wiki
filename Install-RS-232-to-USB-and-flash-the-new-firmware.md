### Patch USB to RS-232 converter cable to 3.3V

Buy one like this:

![USB to RS232 converter](images/USB_RS232.png)

Follow the instruction:

> Hinweis: nach dem Einstellen von 3,3 V und 5,0 V Ausgang (Dies ist an den Mikrocontroller Stromversorgung, keine
Notwendigkeit, die Maschine zu aktualisieren) Bitte legen Sie die kleine Platte ziehen Sie aus dem Computer setzen Sie den Jumper zu nehmen, tun nicht geladen, um Schäden am Gerät zu vermeiden.

Which would be an extreme form of Chinglish if it weren't some randomized assorting of German words.

What it really means:
Open the case (carefully) and set the jumper to 3.3V if you need a 3.3V power supply output. Do so with valid ESD protection.
NOTE: Most USB-cables **provide** 5V or 3.3V, this is not needed here. But always turn on the T-962 on before connecting the USB-cable to avoid some sort of supply over the TX pin.

#### Install the cable

As the simplest mounting option drill a 10mm hole into the top part of the housing (right next to the fan). Use this side because this the lower voltage end of the components, use one of these feed-troughs

![Feed through](images/feedthrough.png)

to lead the cable through the sheet metal. To improve the overall visual experience one could add some kind of cable holder ...

![Cable holder](images/holder.png)

Wire the other end to the board. Note, that if it needs  an additional 3.3V pin, one could go for the large via next to the microprocessor.

![ISP connector](images/ISPcon.jpeg)

On my USB-RS232 the wire colours are:

    BLACK = GND → GND
    GREEN = TXD (output) → RXD
    WHITE = RXD (input) → TXD
    RED = VCC  (5V or 3.3V) → leave unconnected

#### Build the firmware and possibly lcp2isp

Simply clone the git rep for the firmware under https://github.com/UnifiedEngineering/T-962-improvements.git and type make (having build-essentials and  arm-none-eabi-gcc installed!)

Under Linux use 'lcp2isp' as in http://sourceforge.net/projects/lpc21isp/, the sourceforge sources are a tar archive, so I suggest:

    $ tar xvf lpc21isp_197.tar.gz
    $ cd lpc21isp_197
    $ git init; git add .; git commit -m "as downloaded"
    $ make

#### Flash the new firmware the first time

While the new firmware allows to enter the bootloader of the LCP2134 programatically (pressing F1 while it boots), one has to force the micro controller to ISP mode using RESET and n_ISP with the original software.
Simply put 2 returning switches to n_ISP and RESET which allows them to be tied to GND.

The sequence is:
* n_ISP low
* RESET low and Hi-Z again
* n_ISP Hi-Z

This sequence must be done while lpc2isp is already trying to synchronize! 
Note: this is only needed for the first time programming!

See https://github.com/UnifiedEngineering/T-962-improvements/wiki/Flashing-the-LPC21xx-controller
for a nice description on how to do this.

To test the connection use:

    $ ./lpc21isp -detectonly /dev/ttyUSB0 57600 11059

and program it using

    $ ./lpc21isp -hex build/T-962-controller.hex /dev/ttyUSB0 57600 11059

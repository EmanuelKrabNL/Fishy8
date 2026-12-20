# Fishy8
PCB with vintage camera looking footage. A microphone and a fisheye lens.

![Fishy8 PCB 3D render](images/3Dpcb.png)

Okay, name explained first
FISHeYe lens + hi8 = FISHY8!
Original name was FISH8 but FISHY8 sounds more jolly.

## Why have i made this?
Those old sony handycams are increndibly hard to get. Except if you live near the old camera market in barcelona (I still hate that it wasnt open when i was there.), so, why not make one that costs a one time payment of max 120 bucks, and doesnt require extra additions like those 100 dollar converters. but has a 15 dollar converter inside of it! SSo its basically an old camcorder replacement, that i made myself! 
## What does it do?

The caddx ratel 2 (camera), is analog, thus producing cvbs footage. If we add a cvbs to usb c converter, we can make it 'act' like a webcam, and get that old, fissheye looking footage directly on our phone!

## Disclaimer:
this project does not require any firmware, and gets over the 30 dollar limit. I will pay for it with my own money, therefore, the 30 bucks will help, but it wont be enough.

## How to use it?
Well, basically just put all the cables where they belong (lol), use another usbc - usbc cable to plug your phone into the USB-C grabber, and then use an external android camera app that can detect other sources to acutally film the footage.
The included 'joystick', can control if you want your video to be ntsc or pal, and other on screen information, like time etc.


## BOM
For the Bom file, please go here!
Read the [BOM file](BOM.csv) for this project. It includes the PCB order and C2, the 100 µF / 16 V bipolar cap in the audio path. The snap-on holders are something I still want to design.

## Wiring the board

The pin numbers below are from my schematic. Check the labels on the actual modules before plugging them in, especially the grabber and mic.

| PCB connector | Pin 1 | Pin 2 | Pin 3 |
| --- | --- | --- | --- |
| J1 (grabber) | 5 V in | GND | CVBS |
| J2 (camera) | fused 5 V out | GND | CVBS |
| J3 (MAX4466) | fused 5 V out | GND | mic output |
| J4 (grabber audio) | audio out to grabber | GND | |

J1 and J2 are solder pads on the PCB, so they do not need separate board headers. Before powering it, check where the 5 V comes from and that the source can supply the camera and mic. The audio hookup needs a grabber with an analog audio input.

I got a fpv camera with fisheye built in, for easyness: footage looks like this:
<img width="1920" height="7863" alt="image" src="https://github.com/user-attachments/assets/74478870-7d0e-4082-aef5-84f7790e329f" />

so, allat of yap. what does it look like?

PCB
<img width="636" height="632" alt="image" src="https://github.com/user-attachments/assets/a4449cad-d76e-4f96-bfef-897f562eb91d" />

SCHEMATIC
<img width="585" height="535" alt="image" src="https://github.com/user-attachments/assets/db2e0249-a78b-42dc-9065-9c5d9ce463bd" />

3D
<img width="833" height="617" alt="image" src="https://github.com/user-attachments/assets/d011945b-770d-41d5-91ce-cfdaecef1cb7" />
ehh not the pretties, but gets the job done LOL!



I am planning to make a 3d print later on, zo the additional components can snap on!
The PCB itself has no firmware. I use an Android camera app that can select a USB video device.



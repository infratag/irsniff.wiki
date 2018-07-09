# Infrared packet format

[TOC]

## Introduction

This page describes the infrared communication protocol for [Recoil](https://www.theworldisnowgame.com/) laser tag toys made by [Skyrocket, LLC](https://www.skyrocketon.com/).  Information below is not guaranteed to be correct; it is inferred based on observations.

## Carrier

Information is transmitted via bursts of infrared pulses around 38 kHz.  The receiver modules look like [TSOP34838](https://www.vishay.com/docs/82489/tsop322.pdf) or similar so the wavelength of maximum sensitivity is probably about 950nm with 50% at 875-1060nm.

## Bit encoding

An infrared packet consists of:

- Start burst of roughly 3225 us
- Pause of roughly 1480 us
- 21 bits using [F-2F encoding](https://en.wikipedia.org/wiki/Differential_Manchester_encoding) with baseline period of roughly a quarter the length of the start burst
  - To refer to the bits below, these names are used: ```ABCDEFGHIJKLMNOPQRSTU```
  - Note that these 21 bits must have an odd number of "1" bits in them because the burst state must return to "off" at the end of the packet.

## Gun shots

When a gun ([Spitfire](https://www.amazon.com/Recoil-Laser-Combat-Spitfire-Blaster/dp/B071KV9YP1) or [Rogue](https://www.amazon.com/Recoil-Laser-Combat-SR-12-Blaster/dp/B0716C6HZC)) is fired, it emits one or more identical infrared packets.  By default, it emits 2 packets per shot.  An infrared packet emitted when a gun is fired contains the following information:

- ```A```: Odd parity bit for ```BCD``` (ensures number of "1" bits in ```ABCD``` is odd)
- ```BCD```: Gray code shot index.  Incremented every time the gun is fired, though the same packet may be repeated multiple times for a single shot.  Gray code sequence is 001, 101, 111, 011, 010, 110, 100, 000.
- ```EFGHIJ```: Constant value of 001000
- ```K```: Odd parity bit for ```LMNOPQ``` (ensures number of "1" bits in ```KLMNOPQ``` is odd)
- ```LMNOPQ```: Gray code shooter ID.  Gray code table may be found below.
- ```RSTU```: Redundancy check; see below.  These 4 bits will always have even parity for gun shots.

### Total unique messages

Each of the 64 shooter IDs has 8 shot indices resulting in 512 unique messages.

## Grenades

Grenades are modules with many IR emitters facing in different directions.  When triggered, it emits a stream of repeated packets.  The content of a packet is:

- ```ABCD```: Action code
  - Begin assignment: 0100
  - Disarm: 1110
  - End assignment: 1000
  - Explosion: 1100
- ```EFGHI```: Grenade ID
- ```JKLMNOPQ```: Constant value of 00101111
- ```RSTU```: Redundancy check; see below.  These 4 bits will always have odd parity for grenade packets.

When an "explosion" packet is sent, the grenade ID field is equal to the grenade ID in a "disarm" or "end assignment" packet, except that bit ```E``` is inverted.  The grenade ID field always has even parity in "disarm" and "end assignment" messages, and always odd parity in "explosion" messages.  This results in the combined "action code" + "grenade ID" parity being odd in all cases ("begin assignment" messages always use the same even-parity grenade ID).

### Unassigned explosions

When a grenade has not been registered to a specific user, its behavior is relatively simple.  A few seconds after its button is pressed, the grenade repeatedly emits an "explosion" code with grenade ID 00001 for 30 seconds.  If someone presses the button while the grenade is "exploding", the grenade emits a stream of "disarm" codes with the same grenade ID as the explosion (except that bit ```E``` is inverted).

### Assigned explosions

#### Assignment

To attribute grenade damage to a particular player, grenades can also be "assigned" to the player throwing them.  To do this, the grenade button is held down near the player's gun until the grenade starts blinking rapidly.  When the grenade starts blinking rapidly, it emits a "begin assignment" message with grenade ID 10001.  When the button is released, the grenade emits the result of the assignment attempt.

#### Successful assignment

If assignment was successful, the grenade emits an "end assignment" message with a new randomly-assigned grenade ID.  If it emits an "end assignment" message, the grenade's next explosion will contain the grenade ID in the "end assignment" packet (except that bit ```E``` is inverted).

The user is told to perform the assignment near his gun because the gun registers a "hit" upon assignment which the app translates into ownership of that grenade at the game level.  Because there are 15 unique grenade IDs (one of the 5 bits is for parity, and one of the remaining 4-bit values is the unassigned ID) , the probability of two grenades being assigned the same ID is [at least 12%](https://en.wikipedia.org/wiki/Birthday_problem).

#### Unsuccessful assignment

Following an assignment attempt, the grenade sometimes emits a "disarm" message with a new randomly-assigned grenade ID.  If it emits a "disarm" message, the grenade is considered unassigned.

### Total unique messages

- ```RSTU``` is determined by the rest of the message, so does not contribute any unique messages
- There is only 1 valid "begin assignment" message because the grenade ID is always the same
- There are 16 "disarm" and "explosion" messages, 1 for each valid grenade ID.
- There are 15 "end assignment" messages because the grenade ID corresponding to an unassigned grenade is never returned.

Total unique grenade messages: 48

## Redundancy check
The ```RSTU``` bits are determined by the rest of the message.  Each bit forces odd parity with the bitwise-AND operation of a constant and ```ABCDEFGHIJKLMNOPQ```.  The constants for each bit are:

- ```R```: ```10111110000001010```
- ```S```: ```11100000001000011```
- ```T```: ```10001110100101101```
- ```U```: ```00101111001100100```

### Example
So, for instance, if the 17-bit payload is ```00010010000000001```, then we can compute bit ```R``` with:

- ```00010010000000001``` 17 bit payload
- ```10111110000001010``` "R" constant
- ```00010010000000000``` payload AND constant

Because there are two "1" bits in (payload AND constant), ```R``` must be "1" to force odd parity.

## Shooter ID Gray code table

This table maps shooter ID to the corresponding 6-bit Gray code in an infrared gunshot packet.

- 0: 000001
- 1: 100001
- 2: 110001
- 3: 010001
- 4: 011001
- 5: 111001
- 6: 101001
- 7: 001001
- 8: 001101
- 9: 101101
- 10: 111101
- 11: 011101
- 12: 010101
- 13: 110101
- 14: 100101
- 15: 000101
- 16: 000111
- 17: 100111
- 18: 110111
- 19: 010111
- 20: 011111
- 21: 111111
- 22: 101111
- 23: 001111
- 24: 001011
- 25: 101011
- 26: 111011
- 27: 011011
- 28: 010011
- 29: 110011
- 30: 100011
- 31: 000011
- 32: 000010
- 33: 100010
- 34: 110010
- 35: 010010
- 36: 011010
- 37: 111010
- 38: 101010
- 39: 001010
- 40: 001110
- 41: 101110
- 42: 111110
- 43: 011110
- 44: 010110
- 45: 110110
- 46: 100110
- 47: 000110
- 48: 000100
- 49: 100100
- 50: 110100
- 51: 010100
- 52: 011100
- 53: 111100
- 54: 101100
- 55: 001100
- 56: 001000
- 57: 101000
- 58: 111000
- 59: 011000
- 60: 010000
- 61: 110000
- 62: 100000
- 63: 000000

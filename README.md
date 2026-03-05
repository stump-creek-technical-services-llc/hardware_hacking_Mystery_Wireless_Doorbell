# Mystery Wireless Doorbell

![case_front.jpg](photos/case_front.jpg)

![case_rear.jpg](photos/case_rear.jpg)

I grabbed this device because it was $0.99
and it looked like a sound machine.
It turned out to be a doorbell, and not very hackable,
but it was interesting enough to document.

## Inside

Two phillips-head screws on the back.

### Boards

One circuit board.

#### Mainboard

Facing forward is a ring of LEDs:

![case_inside_front.jpg](photos/case_inside_front.jpg)

The good stuff is on the reverse side:

![board_mainboard_rear.jpg](photos/board_mainboard_rear.jpg)

### Chips

#### Fremont Micro Devices FT8440A

![chip_FT8440A.jpg](photos/chip_FT8440A.jpg)

non-isolated PWM power switch

300 mA power supply at 12/15 V

#### 300-480 MHz CMT2220LS OOK Radio Receiver

![chip_CMT2220LS.jpg](photos/chip_CMT2220LS.jpg)

Google suggest it's tuned for 433.92 MHz.

#### Unlabeled Chips

There's this pair of unlabeled chips.

![chip_unlabeled.jpg](photos/chip_unlabeled.jpg)

I checked the pinout for SPI flash ROM,
and neither matched.

There must be a microcontroller and sound generator on this board,
and these are likely them.

The upper chip is connected to the switches.
The lower one is connected to the speaker.

### Antenna

The antenna is interesting.

![case_inside_front.jpg](photos/case_inside_front.jpg)

![case_inside_rear.jpg](photos/case_inside_rear.jpg)

It appears to be a flattened helical antenna.
The board is labeled for a specific thickness of 1.2 mm,
probably to make the antenna work right.

![board_mainboard_label.jpg](photos/board_mainboard_label.jpg)

### Conclusion: Meh

Having only half of the wireless doorbell system,
and not so much as a brand name to go on,
I'm not inclined to put much effort into this hack.

What could be done:

* Figure out what frequency it's tuned to.
* Figure out the relationship between the unlabeled chips.

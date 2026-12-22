# RapidChangeATC Air

The RapidChangeATC Air is a wireless board that goes inside a RapidChange ATC
magazine. It reads the magazine's tool sensor and tool setter and drives the
dust cover, on a battery, so no cable runs from the magazine to your
controller. ncSender talks to it through the
[Wireless Receiver](wireless-receiver.md) or [Wireless USB](wireless-usb.md).

[Order the kit &rarr;](https://www.franciscreation.com/p/ncrapidchangeair)

## Videos

**Part 1: installing the board in the magazine**

<div class="video-embed">
<iframe src="https://www.youtube-nocookie.com/embed/-YUCgMu8hNI" title="RapidChangeATC Air: installation" loading="lazy" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
</div>

[Watch on YouTube &rarr;](https://youtu.be/-YUCgMu8hNI)

**Part 2: setting it up in ncSender**

<div class="video-embed">
<iframe src="https://www.youtube-nocookie.com/embed/cX6dnfxgaTQ" title="RapidChangeATC Air: set it up in ncSender" loading="lazy" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
</div>

[Watch on YouTube &rarr;](https://youtu.be/cX6dnfxgaTQ)

The rest of this page follows part 2.

## Before you start

1. **Pair the board.** Open **Accessories**. **RapidChangeATC Air** should be
   in the list with its battery level, and show as a paired device under the
   Wireless Receiver. If it is not there, press **Pair Device** first.
   [Pairing &rarr;](wireless-receiver.md#pairing)
2. **Install the plugin.** In **Settings &rarr; Plugin Manager**,
   **RapidChangeATC Air** must be installed and switched on.
3. **Home the machine.**

![RapidChangeATC Air in Accessories](../assets/images/accessories/rapidchangeatc-air-accessories.webp)

## The setup wizard

On the **Plugins** tab, open **RapidChangeATC Air**. With a magazine that is
not set up yet, the setup wizard opens by itself. Later you find it on the
**Magazines** page as **Run setup wizard**.

### Step 1: your magazine

Tell ncSender what you have: the collet size and the number of slots. The
picture changes to match.

- **Built-in tool setter**: if the magazine has one, pick the end it is on
  (*At slot 1* or *At last slot*).
- **Dust cover**: switch it on if the magazine has the dust cover. The board
  then opens it before each tool change and closes it after.

![Step 1: what did you get](../assets/images/accessories/rapidchangeatc-air-wizard-magazine.webp)

### Step 2: which way it points

The picture is your machine seen from above. The green line runs from slot 1
to the last slot. Press **Rotate** until the picture lies the way your
magazine will sit on the machine.

![Step 2: which way does it point](../assets/images/accessories/rapidchangeatc-air-wizard-direction.webp)

### Step 3: where slot 1 goes

The map is your machine's travel seen from above, and the white dot is the
spindle.

1. Tap the map where slot 1 should go. The spindle travels there at the safe
   height, and the outline shows the magazine with slot 1 under the spindle.
2. Fine tune with the jog buttons. Hold the real magazine under the spindle
   to check that it fits there.
3. Press **Save**. Slot 1 is saved, and work zero (X and Y) is set there,
   ready for the next step.

![Step 3: where does slot 1 go](../assets/images/accessories/rapidchangeatc-air-wizard-slot1.webp)

### Step 4: drill the locator pin holes

Two locator pins hold the magazine square to the machine. ncSender writes the
program that drills their holes, measured from slot 1.

1. Pick the bit you have. A bit smaller than the pin spirals out to size.
2. Set the depth of the holes.
3. Take the magazine away and press **Load drilling program**. The window
   closes and the program is loaded. X and Y zero are set already.
4. Put the bit on the spoilboard and hold the **Z** position card to set Z
   zero.
5. Press **Cycle** and let the program finish. These holes line the magazine
   up.

![Step 4: drill the locator pin holes](../assets/images/accessories/rapidchangeatc-air-wizard-drill.webp)

When the holes are drilled, press **Clear**. The drilling program is not
needed any more, and its zero is at slot 1. Then open the plugin again: the
wizard carries on from where you left it.

### Step 5: mount the magazine

Press the two locator pins into the holes, set the magazine down onto them
with slot 1 at the end you chose, and bolt it to the table.

![Step 5: pins in, magazine on, bolt it](../assets/images/accessories/rapidchangeatc-air-wizard-mount.webp)

### Step 6: find the heights

This step finds how deep the spindle goes. The bar under the picture is the
tool sensor, live from the board.

1. Press **Go to slot 1**. The spindle goes over the first pocket at the safe
   height.
2. Take the dust cover off for this step.
3. Fit the dowel pin in the collet, without the disc, and jog down over
   slot 1. Turn the spindle by hand: the pin should sit in the middle of the
   pocket and not rub.
4. Leave the nut about a finger's width above the magazine.
5. Pass a finger through the beam. The bar turns red while it is blocked,
   then says **Sensor proven**. Only then can you press **Auto Detect**.
6. Press **Auto Detect** and keep your hands clear: the spindle moves by
   itself. It comes down until the nut breaks the beam, backs up slowly until
   it clears, and then checks both zones.

The engagement depth and both sensor zones are saved.

![Step 6: heights found and checked](../assets/images/accessories/rapidchangeatc-air-wizard-heights.webp)

With a built-in tool setter, its place is worked out from slot 1. A separate
tool setter gets one more page here, with the same map.

### Manual loading

A tool that is not in the magazine is changed by hand, and the spindle comes
to this spot for it. Tap a spot that is easy to reach, fine tune it, and
press **Save**.

![Manual loading area](../assets/images/accessories/rapidchangeatc-air-wizard-manual.webp)

The last page lists what was set. Press **Finish**. Everything the wizard set
is on the **Magazines** page and can be changed there.

![The Magazines page](../assets/images/accessories/rapidchangeatc-air-magazines.webp)

## The first tool change

Take the dowel pin out. If you put a tool into the spindle by hand, ncSender
does not know that yet: no tool button is lit.

When the screen and the spindle don't match, tell it. In the **Terminal**,
type `M61 Q` and the tool number, for example `M61 Q1`, and send it. Nothing
moves, but Tool 1 is now lit.

![M61 Q1 in the Terminal](../assets/images/accessories/rapidchangeatc-air-m61.webp)

- **Unload**: press and hold the button of the tool that is in the spindle.
  The spindle goes to its slot and leaves the tool in its pocket. The sensor
  checks that it is really gone.
- **Load**: press and hold the button of the tool you want. The spindle picks
  it up, the sensor confirms it is in, and its length is measured on the tool
  setter.

When the tool changes work, put the dust cover back on. Press the button on
the board once to see that it opens and closes.

## Your first job

Load a program. Work zero is still at slot 1 from the wizard, so the program
crosses the ATC zone and ncSender warns you.

![The program crosses the ATC Zone](../assets/images/accessories/rapidchangeatc-air-zone-warning.webp)

1. Bring the spindle to where your material starts and hold the **X Y**
   position card. Now the program fits and the warning is gone.
2. Set Z zero on your material the same way, with the **Z** card.
3. Press **Cycle**.

Before every tool change the cover opens, and it closes again when the
spindle leaves. Each tool is checked by the sensor as it is picked up, and
measured on the tool setter. Between tool changes the board switches its
sensor and its lights off to save the battery, and wakes up by itself for the
next one.

[More about the ATC zone &rarr;](../features/keepout-zone.md)

## The board in Accessories

Open **Accessories** and select **RapidChangeATC Air**.

- **Battery**, **Connection** and **Firmware** show at the top. **Update**
  installs a newer firmware when there is one.
- **Dust cover**: opens and closes the cover from here.
- **Hibernate** (hold): switches the board almost completely off.

**Options** (saved on the board):

- **Tool setter** and **IR beam**: the live state of each sensor, with
  **Enabled** and **Invert**. Invert a sensor that reads triggered while
  nothing touches it.
- **Glitch filter**: how long a change must hold before it counts.
- **Has a dust cover**: on when the cover is fitted.

**Power saving:**

- **Hibernate after idle**: minutes without use before the board hibernates.
  Set 0 to never hibernate by itself.
- **Daily quiet time**: a time of day when it hibernates. It is only sent
  while ncSender is running, and never during a tool change or a job.

A hibernating board comes back at the wake time, or when its button is
pressed.

## Troubleshooting

- **The board is not in Accessories.** Pair it again with **Pair Device**,
  and check that the Wireless Receiver or Wireless USB is connected.
- **Auto Detect stays greyed out.** The sensor is not proven yet. Pass a
  finger through the beam until the bar says **Sensor proven**.
- **The bar is red with nothing in the beam.** Switch **Invert** for
  **IR beam** in Accessories.
- **The cover does not move at a tool change.** Check **Dust cover** on the
  **Magazines** page and **Has a dust cover** in Accessories.
- **"This program crosses ATC Zone".** Work zero is too close to the
  magazine. Set X Y zero where your material is.
- **The board does not answer.** It may be hibernating: press its button
  once, or charge the battery.

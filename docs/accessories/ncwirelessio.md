# ncWirelessIO

!!! info "This page is for v1.1 boards"
    A v1.1 board has **ver1.1** printed on the top and **ncWirelessIO ver 1.1**
    on the underside. Have a board printed **ver1.0**? See
    [ncWirelessIO v1.0 &rarr;](ncwirelessio-v1.0.md).

ncWirelessIO gives ncSender **four inputs**, **four switched outputs** and a
**machine-status LED strip port**, linked wirelessly through the
[Wireless USB &rarr;](wireless-usb.md). Mount it at the tool changer and wire
the sensors and the air solenoid there, instead of running cables back to the
control box. Your controller's own inputs and outputs stay free.

It is built for ncSender's [Pneumatic ATC &rarr;](../plugins/pneumatic-atc.md)
plugin: a drawbar sensor, a tool sensor and the clamp solenoid. The two spare
inputs and three spare outputs are yours for anything else.

![ncWirelessIO in its case](../assets/images/accessories/ncwirelessio-v1.1-case.webp)

## Hardware

- **4 inputs**, optically isolated, for 3.3–24 V signals. NPN sensors, PNP
  sensors and plain switches all work.
- **4 switched outputs**, each set to **5, 12 or 24 V** with its own jumper.
  Short-circuit and over-temperature protected.
- **LED strip port** for a **12 V WS2811** strip. It shows machine state the
  same way the [RGB LED &rarr;](smart-rgb-led.md) does.
- **24–48 V DC** supply, reverse-polarity protected.
- **3.5 mm screw terminals** for every input, output and ground, big enough
  for ordinary sensor and solenoid wire.
- **USB-C** for set-up and fast firmware updates.
- Pairs with the [Wireless USB &rarr;](wireless-usb.md), the same one the
  pendant, AutoDustBoot and RGB LED use.

!!! warning "Wireless USB is required"
    ncWirelessIO only talks to ncSender through the
    [Wireless USB &rarr;](wireless-usb.md).

## What's on the board

Everything is printed on the board. The numbers below match the picture.

![ncWirelessIO top view with numbered connectors](../assets/images/accessories/ncwirelessio-v1.1-board-map.webp)

| # | Label on the board | What it is |
|---|---|---|
| 1 | **PWR IN** `+` `−` | Power in, 24–48 V DC |
| 2 | **FUSE** | Resettable fuse for the sensor supply |
| 3 | **INPUT SENSOR V** `5` `24` `12` | Jumper: the voltage on every input's `V` screw |
| 4 | **INPUT COM** `GND` … `V+` | Jumper: PNP or NPN sensors |
| 5 | **INPUT 1** … **INPUT 4** (left to right) | Input terminals. **INPUT PINS: G S V** is printed beside them |
| 6 | Output jumpers, rows `12` `24` `5` | One per output, above its terminal: that output's voltage |
| 7 | Output terminals `−` `+` | One per output. From the left: **OUT4**, **OUT3**, **OUT2**, **OUT1** (printed below the jumpers) |
| 8 | **GND** | Three spare ground screws |
| 9 | **BOOT** | Pairing button |
| 10 | **USB** | USB-C |
| 11 | **LED STRIP** `GND` `DAT` `12V` | Plug for the LED strip |
| 12 | Status light | Shows machine state and pairing (see [Status light](#status-light)) |

The underside repeats the terminal names (**INPUT 1** … and `V S G`, mirrored), so
you can check your wiring with the board turned over.

## Power

Connect a **24–48 V DC** supply to **PWR IN**: `+` to the supply's positive,
`−` to its negative.

<figure class="wio-fig" markdown>
![](../assets/images/accessories/ncwirelessio-v1.1-power.webp)
</figure>

- Wired backwards, the board stays off and nothing is damaged. Swap the wires.
- **PWR IN** is a plug-in terminal: pull the plug off the board, screw the
  supply wires into it, and push it back on.
- v1.1 has no **PWR OUT**. To power another accessory from the same supply,
  run its wires from the supply itself.
- With a **24 V** supply, outputs set to `24` get slightly less than 24 V. Use
  a 36 V or 48 V supply if a 24 V load needs a full 24 V.
- USB-C alone powers the brain of the board, enough to set it up and update it.
  Inputs, outputs and the LED strip need **PWR IN**.

## Inputs

Each input has a 3-screw terminal:

<figure class="wio-fig" markdown>
![](../assets/images/accessories/ncwirelessio-v1.1-inputs.webp)
<figcaption>INPUT 1 to INPUT 4, left to right. Every terminal is G, S, V.</figcaption>
</figure>

| Screw | Name | Wire it to |
|---|---|---|
| `G` | Ground | The sensor's ground or `0 V` wire |
| `S` | Signal | The sensor's output wire, or one side of a switch |
| `V` | Sensor supply | The sensor's power wire, or the other side of a switch |

Each input has a **blue light** near its terminal. It is on while the input
is active, so you can check a sensor without opening ncSender.

### Sensor supply jumper (INPUT SENSOR V)

The `V` screw on all four inputs carries the same voltage. Choose it with the
**INPUT SENSOR V** jumper (**3** in the picture). Its columns are printed `5`,
`24` and `12`:

<figure class="wio-fig" markdown>
![](../assets/images/accessories/ncwirelessio-v1.1-insel.webp)
<figcaption>INPUT SENSOR V: where the shunt goes for 5, 24 and 12 V.</figcaption>
</figure>

| Voltage | Shunt position |
|---|---|
| **5 V** | Bottom row, left pair (under `5` and `24`) |
| **24 V** | Middle column, top to bottom (under `24`) |
| **12 V** | Bottom row, right pair (under `24` and `12`) |

Pick the voltage your sensors are rated for. Most inductive proximity sensors
take 12–24 V. The sensor supply is protected by a resettable fuse (**FUSE**). It
cuts out on a short and comes back once the short is removed.

### NPN or PNP (INPUT COM)

The **INPUT COM** jumper (**4** in the picture) sets the sensor type for all
four inputs. Its three pins run top to bottom: `GND`, COM, `V+`.

<figure class="wio-fig" markdown>
![](../assets/images/accessories/ncwirelessio-v1.1-com.webp)
<figcaption>INPUT COM: one setting for all four inputs.</figcaption>
</figure>

| Shunt position | Use it for |
|---|---|
| **Bottom two pins** (COM and **V+**) | **NPN** sensors (they switch their output to ground) |
| **Top two pins** (COM and **GND**) | **PNP** sensors (they switch their output to the supply), and plain switches |

Mixing types? Use the setting that suits most of them. A plain switch works on
either setting if you wire it between `S` and the right screw: `S`–`V` with
**COM** on **GND**, or `S`–`G` with **COM** on **V+**.

### Sample wiring

=== "NPN sensor"

    <figure class="wio-fig" markdown>
    ![](../assets/images/accessories/ncwirelessio-v1.1-npn.webp)
    </figure>

    - **INPUT COM** on the bottom two pins (**V+** side).
    - **INPUT SENSOR V** on the sensor's voltage.
    - Brown to `V`, black to `S`, blue to `G` (standard sensor colours; check
      your sensor's label).

=== "PNP sensor"

    <figure class="wio-fig" markdown>
    ![](../assets/images/accessories/ncwirelessio-v1.1-pnp.webp)
    </figure>

    - **INPUT COM** on the top two pins (**GND** side).
    - **INPUT SENSOR V** on the sensor's voltage.
    - Brown to `V`, black to `S`, blue to `G`.

=== "Switch"

    <figure class="wio-fig" markdown>
    ![](../assets/images/accessories/ncwirelessio-v1.1-switch.webp)
    </figure>

    For limit switches, reed switches, pressure switches and similar dry
    contacts.

    - **INPUT COM** on the top two pins (**GND** side).
    - One switch wire to `V`, the other to `S`. `G` stays empty.
    - Any **INPUT SENSOR V** setting works. `5` is gentlest on the contacts.

## Outputs

Each output has a 2-screw terminal and its own voltage jumper.

<figure class="wio-fig" markdown>
![](../assets/images/accessories/ncwirelessio-v1.1-outputs.webp)
<figcaption>OUT4 to OUT1, left to right. Each output: terminal − +, its jumper below.</figcaption>
</figure>

| Screw | What it does |
|---|---|
| `−` (left) | Connected to ground while the output is on |
| `+` (right) | The voltage set by that output's jumper. Always on |

Connect the load between `−` and `+`. When ncSender turns the output on, the
load runs. Each output has a **blue light**, between its jumper and its terminal, that is on while the output is on.

### Output voltage jumpers (OUT1 … OUT4)

Each output has its own jumper, directly above its terminal (**6** in the
picture). Its rows are printed `12`, `24` and `5` from the top:

<figure class="wio-fig" markdown>
![](../assets/images/accessories/ncwirelessio-v1.1-outsel.webp)
<figcaption>An output jumper (OUT1 shown): where the shunt goes for 12, 24 and 5 V.</figcaption>
</figure>

| Voltage | Shunt position |
|---|---|
| **12 V** | Right column, top pair (`12` and `24` rows) |
| **24 V** | Across the middle row (`24`) |
| **5 V** | Right column, bottom pair (`24` and `5` rows) |

Each output can use a different voltage. From the left, the terminals are
**OUT4**, **OUT3**, **OUT2**, **OUT1**.

!!! warning "Set the jumper before you connect the load"
    A 12 V solenoid on an output set to `24` runs hot and can burn out.

### Sample wiring: air solenoid

<figure class="wio-fig" markdown>
![](../assets/images/accessories/ncwirelessio-v1.1-solenoid.webp)
<figcaption>A 24 V solenoid valve on OUT1, jumper across the middle row.</figcaption>
</figure>

1. Set the **OUT1** jumper to `24`, across the middle row (or to your valve's voltage).
2. Connect the valve's two wires to OUT1 `−` and `+`. Either way round.
   OUT1 is the rightmost output terminal.
3. Turn OUT1 on from ncSender to check the valve clicks.

Solenoids, relays and other coils are safe to connect directly. The board
already has the protection diode a coil needs.

### What an output can drive

- Up to about **0.8 A** per output.
- Solenoid valves, relay coils, small fans, pumps, indicator lamps.
- If an output is shorted it switches off and recovers on its own once the
  short is removed.
- Bigger loads (spindle contactors, vacuum motors): drive a relay or contactor
  from the output, not the load itself.

### Fail-safe

An output can be set to **switch off on its own if the link to ncSender is
lost**, for example if the PC sleeps or the Wireless USB is unplugged. Use it
for anything that should not stay on unattended.

### Output roles

An output can be given a **role**. With a role, ncWirelessIO looks after that
output itself, from the spindle speed ncSender sends it, so it behaves the
same whether or not a job or a tool change is running. Each output has one
role at most, and the board remembers it when it is switched off.

| Role | What the output does | Set from |
|---|---|---|
| None | Only what ncSender, a macro or a switch tells it. The default. | — |
| **Drawbar** | The clamp valve. It never turns on while the spindle could be turning, and switches off at once if the spindle starts. | Pneumatic ATC: the clamp output |
| **Water pump** | Turns on when the spindle starts. Switches off once the spindle has been stopped for the idle time you choose. | Pneumatic ATC: Advanced tab, Spindle Water Pump |

**Drawbar.** Releasing the tool while the spindle turns can throw the tool or
damage the taper, so the drawbar output is blocked whenever the spindle is
turning, or ncWirelessIO hasn't heard from ncSender for 3 seconds and can't
be sure. ncSender blocks the release too and shows *Drawbar Release Blocked*.
The Pneumatic ATC plugin gives the role to whichever ncWirelessIO output you
pick as the clamp output, in any profile.

**Water pump.** For a water-cooled spindle. The pump starts with the spindle,
and keeps running for the idle time after the spindle stops, so the spindle
cools down before the water does. Choose 30 seconds (for checking the
wiring), 5, 10, 15 or 20 minutes; 10 minutes if you don't choose.

- You can still switch the pump yourself. Switched off while the spindle runs,
  it stays off until the spindle next starts. Switched on while the spindle is
  stopped, it runs for the idle time, then switches off.
- If ncWirelessIO stops hearing from ncSender, it treats the spindle as
  stopped, so the pump still switches off after the idle time instead of
  running all night.
- Moving the pump to another output switches the old output off.
- The pump can't share an output with the clamp valve.

## LED strip

Plug a **12 V WS2811** strip into **LED STRIP**:

<figure class="wio-fig" markdown>
![](../assets/images/accessories/ncwirelessio-v1.1-strip.webp)
<figcaption>Connect the strip's input end (the end its arrows point away from).</figcaption>
</figure>

The strip works exactly like the [RGB LED &rarr;](smart-rgb-led.md): white at
idle, green while running, red on an alarm, a light show when a job finishes,
and so on. Set it up with the **RGB LED** plugin, the same way. The strip's
power comes from the board through a resettable fuse.

After the machine has sat **Idle for 5 minutes**, the strip dims to its
lowest level, and comes back the moment the machine moves or changes state.

No strip? The **status light** on the board shows the same colours.

## Input and output mapping

| On the board | In ncSender | Light on the board |
|---|---|---|
| INPUT 1 | Input 1 | Blue, near INPUT 1 |
| INPUT 2 | Input 2 | Blue, near INPUT 2 |
| INPUT 3 | Input 3 | Blue, near INPUT 3 |
| INPUT 4 | Input 4 | Blue, near INPUT 4 |
| OUT1 (rightmost) | Output 1 | Blue, near OUT1 |
| OUT2 | Output 2 | Blue, near OUT2 |
| OUT3 | Output 3 | Blue, near OUT3 |
| OUT4 (leftmost) | Output 4 | Blue, near OUT4 |

For a pneumatic tool changer:

| Device | Connect to | Settings |
|---|---|---|
| Drawbar sensor | **INPUT 1** | **INPUT COM** to match the sensor (NPN or PNP) |
| Tool sensor | **INPUT 2** | Same |
| Clamp / unclamp solenoid | **OUT1** | **OUT1** jumper on the valve's voltage |
| Taper blow (optional) | Air only: teed off the release line | Turn on **Taper Blow / Cone Clean** in the plugin |

See [Wiring a pneumatic ATC](#wiring-a-pneumatic-atc) for the whole picture.

## Wiring a pneumatic ATC

A typical set-up with an air-operated ATC spindle (gPenny or similar). On
these spindles the air fittings, the motor cable and the sensor cable all
come out of the top. The air parts and the spindle are not part of
ncWirelessIO. They are drawn so you can see where everything goes.

For a full worked example with a water-cooled spindle, an H100 VFD and an
SLB-EXT, see the user guide
[Water-cooled Pneumatic ATC &rarr;](ncwirelessio-water-cooled-atc.md).

Spindles wire their sensors one of two ways. Pick the tab that matches yours.

=== "Shared sensor wires (4 wires)"

    <figure class="wio-fig wio-fig--wide" markdown>
    ![Wiring diagram: power supply to PWR IN, solenoid valve coil to OUT1, the spindle's four-wire sensor plug to INPUT 1 and INPUT 2, the motor plug to the VFD, and the air line from the regulator through the valve to the release fitting on top of the spindle](../assets/images/accessories/ncwirelessio-atc-wiring.svg)
    <figcaption>Both sensors share +V and 0 V: four wires in total.</figcaption>
    </figure>

=== "Separate wires per sensor (3 + 3)"

    <figure class="wio-fig wio-fig--wide" markdown>
    ![Wiring diagram: as before, but each sensor has its own brown, black and blue wires, the drawbar sensor's to INPUT 1 and the tool sensor's to INPUT 2](../assets/images/accessories/ncwirelessio-atc-wiring-3wire.svg)
    <figcaption>Each sensor has its own brown, black and blue: one set per input.</figcaption>
    </figure>

**Electrical**

1. **Power**: your 24–48 V supply to **PWR IN**.
2. **Valve**: the solenoid coil's two wires to **OUT1**, either way round. Set
   the **OUT1** jumper to the coil's voltage (usually 24 V).
3. **Sensors**: the drawbar sensor (tool released) goes to **INPUT 1**, the
   tool sensor (tool clamped) to **INPUT 2**. Use the pinout on your
   spindle's sheet.
    - **Shared wires (4)**: +V to INPUT 1 `V`, 0 V to INPUT 1 `G`, the
      released signal to INPUT 1 `S`, the clamped signal to INPUT 2 `S`.
      INPUT 2 only needs its `S` wire: every input shares the same `V` and
      `G`.
    - **Separate wires (3 + 3)**: each sensor to its own input, brown to `V`,
      black to `S`, blue to `G`.
4. Set **INPUT SENSOR V** to the sensors' voltage and **INPUT COM** to their
   type. Most ATC spindle sensors are **24 V NPN**. Check your spindle's sheet.
5. The **motor plug** goes to your VFD as usual. It does not connect to
   ncWirelessIO.

**Air**

1. Compressor to a **filter / regulator**, set to the pressure your spindle
   asks for.
2. Regulator to the valve's **inlet** (marked `P` or `1`).
3. The valve's **outlet** (`A` or `2`) to the **release** fitting on top of
   the spindle (the drawbar cylinder).
4. Put a muffler on the valve's **exhaust** (`R` or `3`).
5. **Taper blow (optional)**: if your spindle has a second fitting for cone
   clean, tee it off the line to the release fitting, then turn on **Taper Blow / Cone Clean**
   in the plugin. Air then blows through the taper whenever the drawbar is
   open.

!!! warning "Use a normally closed valve"
    Use a **3/2 normally closed** valve, or a **5/2 single-solenoid** valve
    with spring return. With the coil off, the release port vents and the
    spindle's springs keep the tool clamped. A power cut, a lost link or a
    crashed PC then never drops a tool. ncWirelessIO also switches OUT1 off by
    itself if it stops hearing ncSender.

**Check it before the first tool change**

- With the spindle stopped, turn OUT1 on from ncSender: the
  drawbar releases and **INPUT 1**'s blue light comes on. Turn it off: the light goes off.
- Put a tool holder in the spindle and clamp it: **INPUT 2**'s light comes on.
  Take it out: it goes off.
- If a light does the opposite, check **INPUT COM** against the sensor type.

**In ncSender**

Open the **Pneumatic ATC** plugin and pick the **ncSender Wireless ATC**
profile. It uses OUT1 for the valve, INPUT 1 for the drawbar sensor and
INPUT 2 for the tool sensor, so there is nothing else to set for the wiring.
See [Pneumatic ATC &rarr;](../plugins/pneumatic-atc.md) for the rack and tool
setter.

## Status light

The status light on the board shows the same thing the LED strip does.

| Status light | Meaning |
|---|---|
| Yellow, breathing | Not paired yet, or pairing |
| Amber, blinking | Needs activating (see [Activating &rarr;](wireless-usb.md#activating)) |
| White | Idle, or connected but ncSender is not sending a machine state |
| Green | Running or jogging |
| Amber | Hold |
| Red | Alarm |
| Orange | Door open |
| Teal | Probing |
| Blue | Homing |
| Magenta | Tool change |
| Changing colours, then green breathing | A job just finished |
| Blue, pulsing | Firmware update in progress. Don't power off |

## Getting connected

1. Plug the Wireless USB into the computer running ncSender.
2. Power ncWirelessIO from **PWR IN**.
3. In ncSender, open **Accessories** (the pendant icon in the toolbar) and
   click **Pair Device**. You have **60 seconds**.
4. On the board, hold **BOOT** for **3 seconds**. The status light breathes
   yellow while it looks for the Wireless USB.
    - If **BOOT** is hard to reach, switch the power off and on **three times
      quickly** instead.
    - Or connect the board to the computer with a USB cable and click **Pair**
      on its page in Accessories. See
      [Pairing over a USB cable &rarr;](wireless-usb.md#pairing-over-a-usb-cable).
5. Select **ncWirelessIO** in Accessories. It shows **Connected**.
6. If it shows **!**, click **Activate**. See
   [Wireless USB &rarr;](wireless-usb.md#activating).

## Firmware updates

1. Open **Accessories** and select **ncWirelessIO**.
2. Click **Update to v…** in the Firmware card.
3. Keep the board powered until it finishes. The status light pulses blue.

With the board plugged into the ncSender computer by USB-C, the update goes
over the cable and takes about 20 seconds. Without the cable it goes wirelessly
and takes over a minute. If an update is interrupted, the current
firmware keeps working. Just start again.

## Troubleshooting

- **An input never turns on.** Check its blue light while you trigger the
  sensor. If the light stays off: check the **INPUT COM** jumper matches the
  sensor (NPN or PNP), check **INPUT SENSOR V** is on the sensor's voltage, and
  check `G`, `S`, `V` are not swapped.
- **An input is always on.** The **INPUT COM** jumper is probably on the wrong
  side for the sensor type.
- **All sensors stopped at once.** The sensor supply fuse has tripped, usually
  a shorted sensor cable. Fix the short; it recovers by itself.
- **An output's light comes on but the load doesn't run.** Check the output's
  jumper is fitted, and that **PWR IN** has power. USB-C alone does not power
  the outputs.
- **A load runs weakly.** Check the output's jumper voltage, and with a 24 V
  supply see [Power](#power).
- **Status light blinks amber.** The board needs activating. See
  [Activating &rarr;](wireless-usb.md#activating).
- **Status light breathes yellow.** It is not paired. See
  [Getting connected](#getting-connected).

## Specifications

| | |
|---|---|
| Supply | 24–48 V DC, reverse-polarity protected |
| Inputs | 4, optically isolated, 3.3–24 V, NPN, PNP or switch |
| Sensor supply | 5, 12 or 24 V by jumper, resettable fuse |
| Outputs | 4 switched, 5, 12 or 24 V per output by jumper, about 0.8 A each, short-circuit protected |
| LED strip | 12 V WS2811, fused |
| Connection | Wireless, through the ncSender Wireless USB |
| USB | USB-C, for set-up and updates |
| Size | 70 × 68 mm |

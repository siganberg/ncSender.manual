# Wireless Receiver

The Wireless Receiver (Wireless RX) receives the touches from a wireless probe,
such as the [AutoZeroAir &rarr;](autozeroair.md), the
[Auto Zero Touch Wireless &rarr;](auto-zero-touch-wireless.md) or the
[nc3DAir &rarr;](nc3dair.md), and passes them to your CNC
controller's probe input over a short wire. Your controller sees a normal
probe input, so the probe works with any sender: ncSender, gSender or others.

With ncSender, the receiver also replaces the
[Wireless USB &rarr;](wireless-usb.md): the Pendant, AutoDustBoot, RGB LED and
Wireless I/O pair to it the same way.

![Wireless Receiver wired and powered](../assets/images/accessories/wireless-receiver-test.webp)

!!! danger "5 V only"
    Power the receiver from a **5 V** probe or toolsetter port **only**.
    **Never connect it to 12 V or 24 V.** More than 5 V permanently damages
    the receiver. If you are not sure what your controller's port supplies,
    measure it before you connect.

## What you need

- A **small flat screwdriver** for the terminal block.
- A **pick or other pointy tool** to press the pairing button. With ncSender,
  you can start pairing from **Accessories** instead.
- A free **probe** or **toolsetter** input on your controller, with a
  **5 V** supply next to it. **5 V only: not 12 V, not 24 V.**
- For ncSender: a **USB cable** to the computer running ncSender.

## Connectors

![Wireless Receiver connectors and pins](../assets/images/accessories/wireless-receiver-pinout.webp){ .center width="560" }

| Connector | Pins (left to right, as pictured) | Use |
|---|---|---|
| **J1** (top) | Signal · GND · **5 V only** | To the controller's probe or toolsetter input |
| **J2** (bottom left) | V+ · GND · Signal | Input 1: another wired probe or a wired toolsetter (optional) |
| **J3** (bottom right) | V+ · GND · Signal | Input 2: another wired probe or a wired toolsetter (optional) |
| **USB-C** | | To the computer running ncSender (optional) |
| **Pairing button** | | Hold 3 s to open the pairing window |

## Wiring

Wire **J1** to your controller with three wires:

| J1 pin | Goes to |
|---|---|
| **5 V only** | The controller's 5 V supply for the probe port. **Never 12 V or 24 V** |
| **GND** | The controller's ground |
| **Signal** | The controller's probe or toolsetter input |

1. Slide each wire into the terminal block.
2. Tighten each screw with the flat screwdriver.
3. Give each wire a gentle tug to check it holds.
4. Plug the terminal block into the receiver.

Check your controller's manual for the pin order of its probe port.

### Wired probe inputs

**J2** and **J3** let you keep a wired probe on the same controller input,
for example a wired toolsetter (TLS) or a second wired probe. The inputs and
the wireless probe are joined by **OR**: a trigger on any of them triggers
**J1**. So one controller input serves the wireless probe and up to two wired
ones.

- **V+** is the same 5 V that powers the receiver, to power the wired probe.
- **Signal** accepts 3.3–5 V. A high signal counts as triggered; an
  unconnected input reads as not triggered. For a sensor that pulls the signal
  to ground instead, see [Which sensors work](#which-sensors-work).
- A blue light next to the inputs lights while each input is triggered.

### Which sensors work

Any sensor or switch that runs on **5 V** works on **J2** and **J3**. What
changes is the **Pull-up** setting for that input:

| Sensor output | Examples | Pull-up |
|---|---|---|
| **NPN** (open collector, pulls the signal to ground) | Most optical sensors and many proximity sensors | **On** |
| **PNP** (pushes the signal up to V+) | Sensors with a part number ending in **-P** or **-BY** | Off |
| **Push-pull** (drives the signal high and low) | Toolsetters and touch probes with built-in electronics | Off |
| **Plain switch** wired **V+** to **Signal** | Mechanical toolsetters, touch plates | Off |
| **Plain switch** wired **Signal** to **GND** | Mechanical toolsetters, touch plates | **On** |

Settings for sensors we have tested:

| Sensor | Pull-up | Invert |
|---|---|---|
| **Sienci toolsetter (TLS)** | **On** | Off |
| **Panasonic PM-U25** optical sensor (black wire as Signal) | **On** | Off |

If you are not sure which type you have, check the sensor's datasheet for
**NPN** or **PNP**. To set it, see
[Pull-up for NPN sensors](#pull-up-for-npn-sensors).

!!! warning "The sensor must run on 5 V"
    **V+** on J2 and J3 is 5 V. Many proximity sensors need 6 V or more and
    will not switch reliably on 5 V. Check the sensor's supply voltage before
    you buy or wire it.

### Example: Sienci SLB-EXT

On an SLB-EXT with a wired toolsetter, the receiver takes the toolsetter's
place on the **TLS** port, and the toolsetter moves to **J2** (or **J3**).
One controller input then serves both the wireless probe and the toolsetter.

<figure class="wio-fig wio-fig--wide" markdown>
![Wiring diagram on the SLB-EXT board: the receiver's J1 goes to the TLS port (5 V to V+, Signal to TLS, GND to GD) and the wired toolsetter goes to J2 (V+, GND, Signal)](../assets/images/accessories/wireless-receiver-slb-ext-wiring.webp)
<figcaption>Wireless Receiver on the SLB-EXT's TLS port, with the wired toolsetter on J2.</figcaption>
</figure>

| Receiver J1 | SLB-EXT TLS port |
|---|---|
| **5 V only** | **V+** |
| **Signal** | **TLS** |
| **GND** | **GD** |

| Toolsetter | Receiver J2 (or J3) |
|---|---|
| **V+** | **V+** |
| **GND** | **GND** |
| **Signal** | **Signal** |

The Sienci toolsetter is an NPN sensor. After wiring, turn on **Pull-up** for
that input and leave **Invert** off: see
[Pull-up for NPN sensors](#pull-up-for-npn-sensors).

![Wired inputs card in Accessories with Pull-up on and Invert off for Input 2](../assets/images/accessories/wireless-receiver-wired-inputs.webp){ .center width="430" }

*A Sienci toolsetter on Input 2 (J3): Pull-up on, Invert off.*

### Invert a wired input

If a wired probe or toolsetter reads **triggered** while nothing touches it,
invert that input on the receiver, not on the controller (the controller's
invert would flip the wireless probe too):

1. Connect the receiver to ncSender by USB.
2. Open **Accessories** and select **Wireless Receiver**.
3. In the **Wired inputs** card, turn on **Invert** for **Input 1** (J2) or
   **Input 2** (J3).

The change takes effect at once and is kept on the receiver, so it still
applies with ncSender closed. The blue light follows the inverted signal.

### Pull-up for NPN sensors

An **NPN** sensor only pulls its signal to ground, so the receiver cannot see
it trigger until you turn on **Pull-up** for that input. The same goes for a
plain switch wired between **Signal** and **GND**.

1. Connect the receiver to ncSender by USB.
2. Open **Accessories** and select **Wireless Receiver**.
3. In the **Wired inputs** card, turn on **Pull-up** for **Input 1** (J2) or
   **Input 2** (J3).
4. Trigger the sensor and watch the **State** column. If it reads
   **Triggered** while nothing is in the sensor, turn on **Invert** for that
   input too.

Like Invert, the setting is kept on the receiver. Leave **Pull-up** off for an
input with nothing connected: with it on, an empty input reads as triggered.

If you don't see a **Pull-up** column, update the receiver's firmware from
**Accessories**.

!!! tip "Unreliable triggers on a long cable"
    If an NPN sensor triggers by itself or misses triggers, usually on a long
    or noisy cable, add your own pull-up resistor instead: clamp a **4.7 k to
    10 k** resistor between **V+** and **Signal** in the same screw terminal
    as the sensor wires, and turn **Pull-up** off for that input. The resistor
    gives a stronger signal than the built-in pull-up.

![Tightening the terminal block](../assets/images/accessories/wireless-receiver-terminal.webp)

The receiver is powered from the controller. USB is only needed for ncSender.

### Probe invert

The receiver's output is open-drain and **normally closed**: it holds the
signal low at rest and releases it on contact. Most controllers then need the
probe input inverted.

Touch the magnet to the plate and watch your controller's probe pin. If it
shows triggered while nothing is touching, invert the probe input. In
ncSender, turn on **Invert** for the **Probe** row (or **Toolsetter**, if you
wired that input) in the Setup Wizard's
[Switches & probe &rarr;](../getting-started/setup-wizard.md#switches-probe)
step. In another sender, use its probe invert setting.

## Where to mount it

Mount the receiver **up high, with a clear view of the machine**, for
example on the arm of the ncSender screen. Don't put it behind the controller
box or inside a metal enclosure: metal blocks the radio.

![Receiver mounted on the screen arm](../assets/images/accessories/wireless-receiver-mounted.webp)

## Pairing

The receiver must be powered to pair.

**With the button:**

1. Put the probe into pairing mode. For the Auto Zero Touch Wireless, see
   [Pairing &rarr;](auto-zero-touch-wireless.md#pairing). For the nc3DAir, see
   [Pairing &rarr;](nc3dair.md#pairing).
2. On the receiver, press and hold the pairing button with the pick for
   **3 seconds**. The pairing window stays open for **60 seconds**.
3. The probe's light turns green when it's paired.

![Pressing the pairing button](../assets/images/accessories/wireless-receiver-pair-button.webp)

**From ncSender:** open **Accessories** and click **Pair Device**. It opens the
same 60-second window. See
[Pairing a new device &rarr;](wireless-usb.md#pairing-a-new-device).

**Over a USB cable:** with the probe connected to the computer by USB, click
**Pair** on the probe's page in Accessories. ncSender opens the window and puts
the probe into pairing mode, so you press nothing. See
[Pairing over a USB cable &rarr;](wireless-usb.md#pairing-over-a-usb-cable).

## Replacing the Wireless USB

If you already use the ncSender Wireless USB:

- **Only one can be connected.** Unplug the Wireless USB and plug in the
  receiver.
- **Pair your accessories again.** They were paired to the Wireless USB, not
  to the receiver. Pair the Pendant, AutoDustBoot, RGB LED and Wireless I/O
  one by one, as described in
  [Pairing a new device &rarr;](wireless-usb.md#pairing-a-new-device).

![Wireless Receiver in Accessories](../assets/images/accessories/accessories-wireless-receiver.webp){ .center width="520" }

The receiver holds up to 8 paired devices. In **Accessories**, the Pairing
card of a device paired to it still reads *Paired to this Wireless USB.*

## Light and beep

| Light | Meaning |
|---|---|
| Solid red | Probe contact |
| Fast red blink | Fail-safe: the probe in use went quiet (see below) |
| Green | Ready. It stays green while idle, including when the probe is asleep or not connected yet |
| White, breathing | Pairing window open, or nothing paired yet |
| Slow red blink | Not activated |
| Blue, breathing | Firmware update in progress |

On every contact the receiver **beeps**, and gives a lower beep on release.
The beep only sounds while it is connected to ncSender over USB.

## Fail-safe

If the probe in use goes quiet for **3 seconds**, for example out of range or
with a flat battery, the receiver reports a **contact**. A probe move then
stops instead of driving the bit into the plate. When the probe goes to
sleep, it tells the receiver first, so a sleeping probe does not trigger the
fail-safe.

## Ignore a wireless probe

A probe that loses its link while touched, or a probe that is switched off
and left in the fail-safe, keeps **J1** triggered, and no other probe can be
used. To free the output, open **Accessories**, select the probe (**3D Wireless Probe**
or **Wireless Probe**) and turn off **Use this probe** in the **Probe input**
card. The receiver then ignores that probe until you turn it back on.

## Firmware updates

With ncSender, update the receiver from **Accessories**: select **Wireless
Receiver** and click **Update to v…** in the Firmware card. It updates over
its USB cable. See
[Updating firmware &rarr;](wireless-usb.md#updating-firmware).

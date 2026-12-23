# nc3DAir

The nc3DAir is a kit that makes a 3D touch probe wireless. A small board with
a battery plugs into the probe's USB-C socket, and a case closes around it.
Every touch goes to the [Wireless Receiver &rarr;](wireless-receiver.md),
which passes it to your controller's probe input. No cable runs to the probe,
so it can sit in the tool rack and be loaded like any other tool.

Because the receiver is wired to the controller, the nc3DAir works with any
sender, not only ncSender. You only need ncSender to change its settings, and
the free Community version is enough for that.

In ncSender it is listed in **Accessories** as **3D Wireless Probe**.

[Get the nc3DAir &rarr;](https://www.franciscreation.com/p/nc3dair)

<div class="video-embed">
<iframe src="https://www.youtube-nocookie.com/embed/su4HAd879gA" title="nc3DAir: assembly and setup" loading="lazy" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
</div>

[Watch on YouTube &rarr;](https://youtu.be/su4HAd879gA)

## In the kit

- The **two halves of the case**
- The **battery**
- The **wireless board**
- The **screws**

![The nc3DAir kit](../assets/images/accessories/nc3dair-kit.webp)

If you ordered the kit with the receiver, you also get the **Wireless
Receiver** and the wire that connects it to your controller. One end plugs
into the receiver, the other end goes to the probe input of your controller.
See [Wireless Receiver &rarr;](wireless-receiver.md#wiring).

**Needed, not in the kit:**

- The **3D touch probe** itself, with a USB-C socket.
- A **Wireless Receiver**, if you don't have one yet.
- A small screwdriver for the case screws.

## Before you start

- The probe should already be **mounted on its tool holder**.
- The probe should already be **dialed in**, so the tip runs true. Do this
  before the case goes on.

## Assembly

1. **Connect the battery to the board.** The light turns **yellow**: the
   board is on, but not paired yet.

    ![Battery connected, yellow light](../assets/images/accessories/nc3dair-battery.webp)

2. **Plug the board into the probe's USB-C socket.** The light on the probe
   comes on too.

    ![Plugging the board into the probe](../assets/images/accessories/nc3dair-plug.webp)

3. **Slide the board into the first half of the case.** There is a groove for
   it. The board's light and its USB-C port face the side with the two
   openings.

    ![The board in its groove](../assets/images/accessories/nc3dair-case.webp)

4. **Look from the side.** The USB-C port lines up with its opening, and so
   does the light.

    ![USB-C port and light lined up](../assets/images/accessories/nc3dair-side.webp)

5. **Put the battery in its pocket.** Make sure no wire is pinched when the
   case closes.
6. **Press the other half of the case on.**
7. **Put the screws in.** They are self-tapping: stop as soon as you feel
   resistance, and don't over-tighten. Tighten them evenly, a little at a
   time.

    ![Tightening the screws](../assets/images/accessories/nc3dair-screws.webp)

![The assembled nc3DAir](../assets/images/accessories/nc3dair-done.webp)

## Charging

Charge the nc3DAir through the **USB-C port in the side of the case**. You
don't need to open the case.

## Pairing

The nc3DAir pairs to the [Wireless Receiver &rarr;](wireless-receiver.md).

1. **Open the receiver's pairing window.** In ncSender, open **Accessories**
   and click **Pair Device**. Without ncSender, press and hold the receiver's
   pairing button for **3 seconds**. The window stays open for
   **60 seconds**.
2. **Put the probe into pairing mode.** Press the probe tip **three times
   quickly**, then press it a **fourth time and hold it** until the light
   breathes **white**.
3. The light turns **green**. They're paired.

In ncSender, **3D Wireless Probe** now shows under **Paired devices** and in
the list on the left, with its battery level.

![3D Wireless Probe in the paired devices](../assets/images/accessories/nc3dair-paired.webp)

!!! tip "Without pressing the tip"
    With ncSender, you can connect the nc3DAir to the computer with a USB
    cable and pair it from its page in Accessories. See
    [Pairing over a USB cable &rarr;](wireless-usb.md#pairing-over-a-usb-cable).

## Firmware update

Open **Accessories** and select **3D Wireless Probe**. When a newer firmware
is available, the button at the top right says **Update to v…**. Click it.

- The update goes over the radio, or over the cable when the probe is plugged
  into the computer.
- Keep the probe powered until it finishes. It restarts by itself.
- Its settings and its pairing stay as they were.

![Update to v0.1.6](../assets/images/accessories/nc3dair-update.webp)

The **Probe contact** setting below needs firmware **0.1.6** or newer. If you
don't see it, update first.

## Normally open or normally closed

Most 3D probes are **normally open**: touching closes the contact. That is
how the nc3DAir is set when it arrives.

If your probe **opens** the contact when touched, open **Accessories**,
select **3D Wireless Probe** and turn on **Normally closed probe** in the
**Probe contact** card.

The setting is saved on the probe itself, so it stays that way when ncSender
is closed or when you use another sender.

![Probe contact: Normally closed probe](../assets/images/accessories/nc3dair-contact.webp)

**Use this probe**, in the **Probe input** card, stays on. Turn it off only
when another probe should use the same input. See
[Ignore a wireless probe &rarr;](wireless-receiver.md#ignore-a-wireless-probe).

## Receiver and controller

The receiver's output to the controller is **normally closed**, so on most
controllers the probe input has to be inverted.

Touch the probe tip and watch your controller's probe pin. If it shows
triggered while nothing is touching, it reads backwards:

- **In ncSender:** open **Settings &rarr; Firmware** and search for
  **invert probe**. That is setting `$6`. Turn on **Probe**, or
  **Toolsetter** if the receiver is wired to that input.
- **In another sender:** use its probe invert setting.

More in [Probe invert &rarr;](wireless-receiver.md#probe-invert).

## Test it

With the probe in the spindle, touch the tip by hand. The probe's light turns
**red**, the receiver beeps, and your controller shows the probe pin
triggered.

![Touching the tip by hand](../assets/images/accessories/nc3dair-touch.webp)

## Probing

Start a probing routine as usual. The receiver beeps at each touch. In
ncSender, see [3D Probe &rarr;](../features/probing.md#3d-probe).

![Probing with the nc3DAir](../assets/images/accessories/nc3dair-probing.webp)

## Sleep and wake

- **On battery, it goes to sleep after about a minute without use.** For the
  last 15 seconds the light breathes **purple** to warn you, faster at the
  end.
- **On USB power it does not sleep.**
- **To wake it, pick it up or move it.** Plugging in USB also wakes it.
- **Pressing the tip does not wake it.** Always wake it before you probe, and
  wait for the green light.

## Light

| Light | Meaning |
|---|---|
| Green | Connected, ready |
| Yellow | On, but not connected to a receiver |
| Red | Contact: the tip is touching |
| White, breathing | Pairing mode |
| Purple, breathing | About to sleep |
| Slow red blink | Battery low, or locked out (see below) |
| Fast red blink | Not activated |
| Blue, breathing | Firmware update in progress |
| Off | Asleep |

## Battery

- **Low battery:** below about 3.5 V the light blinks red slowly. Charge it
  soon.
- **Lockout:** below about 3.4 V the probe **reports a contact** on purpose,
  so a probing move stops right away instead of driving the tip into the
  part. Charging clears it.

In ncSender, the battery is shown in **Accessories &rarr; 3D Wireless
Probe**.

## Troubleshooting

- **The light stays yellow.** It is not connected to a receiver. Check that
  the receiver is powered, then pair again.
- **The controller shows triggered while nothing touches.** Invert the probe
  input: see [Receiver and controller](#receiver-and-controller). If the
  light on the probe itself is red at rest, switch
  **Normally closed probe**.
- **The probe pin stays triggered and the receiver blinks red fast.** The
  probe went quiet, for example out of range or with a flat battery. See
  [Fail-safe &rarr;](wireless-receiver.md#fail-safe).
- **Nothing happens when I touch the tip.** It may be asleep. Pick it up or
  move it, and wait for the green light.
- **No Probe contact card in Accessories.** Update the probe's firmware.

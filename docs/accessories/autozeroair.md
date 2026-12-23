# AutoZeroAir

The AutoZeroAir is a wireless probe block for setting X, Y and Z zero. The
radio and the battery are inside the block, so nothing is attached to its
side and no wire runs to your controller. Every touch goes to the
[Wireless Receiver &rarr;](wireless-receiver.md), which passes it to your
controller's probe input.

- **Steel, nickel plated.** It is about twice as heavy as an aluminium touch
  plate, so it stays where you put it and is hard to dent.
- **Two ways to probe.** In the hole, where the bit size is found for you, or
  on the outside faces, like a regular probe block.
- **A magnet on a short wire** clips onto the bit.

[Get the AutoZeroAir &rarr;](https://www.franciscreation.com/p/autozeroair)

!!! note "Looking for the conversion kit?"
    The kit that makes a Sienci AutoZero touch plate wireless is
    [Auto Zero Touch Wireless &rarr;](auto-zero-touch-wireless.md).

<div class="video-embed">
<iframe src="https://www.youtube-nocookie.com/embed/aoOmCjgzWG8" title="AutoZeroAir in action" loading="lazy" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
</div>

[Watch on YouTube &rarr;](https://youtu.be/aoOmCjgzWG8)

![The AutoZeroAir](../assets/images/accessories/autozeroair-block-hand.webp)

## AutoZeroAir or Auto Zero Touch Wireless

![Auto Zero Touch Wireless on the left, AutoZeroAir on the right](../assets/images/accessories/autozeroair-block-both.webp)

| | AutoZeroAir | Auto Zero Touch Wireless |
|---|---|---|
| What it is | A complete wireless probe block | A kit for the AutoZero plate you already own |
| Wireless part | Inside the block | A transmitter on the side of the plate |
| Material | Steel, nickel plated | Aluminium plate |
| Probe in the hole | Yes | Yes |
| Probe on the outside faces | Yes | No |

## Needed

- A **Wireless Receiver**. The AutoZeroAir talks to it, so it does not work
  without one. See [Wireless Receiver &rarr;](wireless-receiver.md).

## Wake it before you probe

Pick the block up or give it a shake, and wait for the **green** light. It
goes back to sleep by itself when it is not used, so check the light before
every probe.

## The magnet

The magnet on the wire clips onto the bit. Without it, nothing is detected.

The block is steel, so the magnet also sticks to the block itself, and that
counts as a touch. When you put the magnet down, keep it off the bare metal.

## Probing in ncSender

Open **Probe** and choose **AutoZeroAir** in the list on the left.

![The AutoZeroAir probe type](../assets/images/accessories/autozeroair-block-probe.webp)

- **Set zero for**: **ZXY**, **XY**, **Z**, **X** or **Y**.
- **Touch**: **In the hole** or **Outside faces**. See below.
- **Probe sits on**: tap the corner of the board the block is on.
- **Connection Test**: checks the probe before you start. The badge on the
  picture shows **Probe ready**.

The picture shows where the bit will touch, and the list under it shows each
move in order.

### Outside faces

The bit touches the top of the block, then goes down beside it and touches
two outer faces. Because each touch pushes the block against the material,
it cannot slide.

1. Set the block on the corner of the material.
2. Clip the magnet onto the bit.
3. Jog the bit above the corner of the material, over the flat top of the
   block and away from the hole.
4. Choose **Outside faces** and check **Bit diameter**. With a tool library,
   the loaded tool's diameter is filled in for you, for example
   *Current Tool T4 (6.35mm)*.
5. Press **Start Probe**. At the end the bit lifts and stops over X0 Y0.

![Probing the outside faces](../assets/images/accessories/autozeroair-block-outside.webp)

### In the hole

The bit touches the inside of the hole on each side and finds its centre.
The bit size is measured on the way, so there is nothing to type. Use this
for a bit whose diameter you don't know.

1. Set the block on the corner of the material.
2. Clip the magnet onto the bit.
3. Jog the bit over the hole and lower it in.
4. Choose **In the hole** and press **Start Probe**.

The touches push sideways on the block. If it moves, hold it down with a
finger while it probes.

![Probing in the hole](../assets/images/accessories/autozeroair-block-hole.webp)

### Z only

Choose **Z** under **Set zero for**, put the bit over the top of the block
and press **Start Probe**.

## Pairing and the receiver

The AutoZeroAir pairs to the Wireless Receiver. See
[Pairing &rarr;](wireless-receiver.md#pairing). If your controller shows the
probe as triggered while nothing is touching, see
[Probe invert &rarr;](wireless-receiver.md#probe-invert).

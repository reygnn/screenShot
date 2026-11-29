# Bugs

What goes wrong and is not fixed yet. A bug fixed leaves this file with its fix, which
has a test that fails without it. Decisions where no clear rule says what is right are
in CAVEATS.md.


## In screenShot

### Pictures

At a fractional scale the compositor cuts logical sizes off to whole numbers, so a
monitor's box in the picture can be a pixel wider or narrower than the monitor. Wider,
its last column or row comes twice; narrower, the next monitor covers it.

The stride the compositor gives for a buffer is taken as it is. One of less than four
bytes a pixel would have screenShot read past the buffer.

Little endian only: wl_shm's formats are little endian, and screenShot reads them as
cairo's, which are native. On a big endian machine the colours come out swapped.

### -r

mwc and most wlroots compositors have wp_viewporter. Without it the still is shown at
the output's scale rounded to an integer, unchecked against its size: on a fractional
scale it covers only part of the monitor, and a compositor that checks may reject an
odd size.

The overlay is drawn again on pointer motion. A second configure, or both buffers
still held by the compositor, shows only once the pointer moves; wlroots does neither.

### Errors

A compositor that breaks the connection during startup is reported as one without
wlr-screencopy.


## Outside screenShot

Each with the program and version it was seen with, and where it is fixed upstream.

None known.

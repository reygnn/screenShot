# Caveats

Decisions in screenShot's code where no clear rule says what is right. What goes wrong,
in screenShot or outside it, is in BUGS.md.


## Pictures

A screenshot taken while a toast is up has that toast in it.

Gaps between monitors stay black. With different scales the picture gets the largest
one, so no monitor loses resolution and the others are scaled up.

`-r` works on a still taken first, so menus and tooltips stay as they were, and the
overlay is never in the picture.

Only 8 bit shm formats are taken (XRGB, ARGB, XBGR, ABGR8888). A compositor that
offers only 10 bit ones gets "no shm format".


## Clipboard

On Wayland the clipboard holds a promise, not data: whoever copied hands it over at
each paste. So `screenShot -c` returns at once but leaves a process in the background
until something else is copied or the compositor exits.

A paste whose reader takes no data for 5 seconds is given up, so a hung application
can't block the next one. The reader gets a cut off PNG.

Without `WAYLAND_DISPLAY` the sockets are tried in name order, so `wayland-10` comes
before `wayland-2`.


## Cursor

The crosshair of `-r` comes in the theme's sizes only. When the scale doesn't divide
that size, it gets the largest buffer scale that does and the compositor scales it up.
It is loaded once for the largest scale; the overlay is short lived.


## -r

A drag shorter than one logical pixel in both directions counts as a click.


## -f

A plain file is replaced through a rename, so it shows up complete. It keeps its mode,
but not an owner or ACL other than screenShot's, and other hard links to it keep the
old picture. Into a pipe or device the PNG is written as it comes.

A link is replaced like a file, also one's own: screenShot doesn't write through links,
so none, also not someone else's further on, can lead it to another file.

A pipe of one's own that nobody reads keeps screenShot waiting, as it would a shell.

Someone who can write the folder can swap the name until the rename; whatever lies
there then is replaced, so the picture lands there as a new file, never elsewhere.


## Privacy

A Claude session that runs screenShot sees exactly what is on the screen, also open
mail or a password manager. The toast shows the person at the screen each time; `-q`
hides it.

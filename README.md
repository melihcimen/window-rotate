<p align="center"><img src="assets/logo.png" width="128" alt=""></p>

# Window Rotate (sharp)

This is a fork of [Window Rotate](https://github.com/OwnderDuck/window-rotate)
by OwnderDuck. The only change: windows stay sharp at 90 and 180 degrees.

In the original, the window turns around its exact center. When the width and
height differ by an odd number of pixels, a 90 degree turn puts the window half
a pixel off the pixel grid, so text looks blurry. This fork turns the window
around a whole pixel instead, and snaps to 0/90/180/270 within 4 degrees
(was 1), so it is easy to land on a sharp angle. Angles in between are still
a bit soft, that can't be avoided.

![A window turned 90 degrees. Right: the marked part at 3x, the text stays on the pixel grid](screenshots/rotated-90.png)

A window turned 90 degrees. On the right, the marked part at 3x: the text
stays on the pixel grid.

UUID: `window-rotate@melihcimen.github.io`. Turn off the original before
using this one, since both use Super+R.

To install:

```sh
git clone https://github.com/melihcimen/window-rotate.git
mkdir -p ~/.local/share/gnome-shell/extensions/window-rotate@melihcimen.github.io
cp -r window-rotate/extension.js window-rotate/metadata.json window-rotate/schemas \
  ~/.local/share/gnome-shell/extensions/window-rotate@melihcimen.github.io/
glib-compile-schemas ~/.local/share/gnome-shell/extensions/window-rotate@melihcimen.github.io/schemas
```

Log out and back in, then
`gnome-extensions enable window-rotate@melihcimen.github.io`.

The original README follows.

---

# Window Rotate
Window Rotate is a GNOME extension designed to **rotate windows**.

[<img width="200" src="https://github.com/andyholmes/gnome-shell-extensions-badge/raw/master/get-it-on-ego.svg">](https://extensions.gnome.org/extension/9766/window-rotate/)
<img width="1920" height="1080" alt="Screenshot From 2026-04-18 17-20-08" src="https://github.com/user-attachments/assets/806a9488-8347-49e4-ba40-be3c595a4123" />

## Usage
- Press `Super+R` to enable rotation, move the mouse to control the direction, and press `Super+R` again to exit.
- Press `Super+Shift+R` to reset the rotation angle.
## Features
- **OSD** (On-Screen Display) for the current angle
- **TODO**: Customizable shortcuts
## Bugs
- In some applications (notably certain Qt and GPU-accelerated clients such as kitty), mouse click positions may become offset from the visible cursor after window rotation. GTK and Chromium-based applications appear unaffected. This seems related to input region / pointer coordinate handling for transformed window actors under Wayland.
- Potential blurriness/loss of clarity.
- no OSD in GNOME 45-48
## Video
https://github.com/user-attachments/assets/3f3c900a-4b30-42e0-8a2e-59bfe7b20789

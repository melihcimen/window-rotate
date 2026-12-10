<p align="center"><img src="assets/logo.png" width="128" alt=""></p>

# Window Rotate (sharp)

This is a fork of [Window Rotate](https://github.com/OwnderDuck/window-rotate)
by OwnderDuck. The only change: windows stay sharp at 90, 180 and 270 degrees.

In the original, a turned window looks blurry even at 90 degrees. Mutter draws
a turned window from a half-size copy of it (a mipmap), so the text gets soft.
This fork turns that off for a window while it is turned, and back on when you
reset it. It also turns the window around a whole pixel, so a 90 degree turn
lands on the pixel grid, and snaps to 0/90/180/270 within 4 degrees (was 1).
Angles in between are still a bit soft, that can't be avoided.

![The same window at 90 degrees, before and after, at 4x](screenshots/before-after.png)

The same window turned 90 degrees, at 4x. I checked the fork against a
lossless turn of a screenshot of the window: at 90 and 180 degrees the
pixels match exactly, for both odd and even window sizes.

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
- Angles other than 0/90/180/270 are a bit soft.
- no OSD in GNOME 45-48
## Video
https://github.com/user-attachments/assets/3f3c900a-4b30-42e0-8a2e-59bfe7b20789

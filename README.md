# Bulletin&Border

Bethany Lutheran Church's media app, with two tabs. Everything runs in the browser; files never leave the device.

## Bulletin tab (`bulletin.html`)
Turns the weekly bulletin PDF into a sharp 2160 × 2160 square image for posting.
- Cuts the cover art and church information (page 2) and the Divine Service order of service (page 1) straight from the PDF, with no quality loss
- Adds "Lutheran Service Book (LSB)" under the service heading
- Detects each hymn number and adds its title (LSB hymns 331–966, from the hymnary.org LSB index), in quotes and title case
- Optional border in the liturgical colors: Blue, Purple, Green, White, Gold, Scarlet, Red, Black

## Border tab (`border.html`)
Adds the same colored border to every photo and video in a batch, with presets saved on the device. Videos keep their sound.

`index.html` is the tab bar; each tool loads in its own frame and keeps its work when you switch tabs.

## Install on iPhone
Open https://spratticus00.github.io/Bulletin-Border/ in Safari, tap Share, then **Add to Home Screen**.

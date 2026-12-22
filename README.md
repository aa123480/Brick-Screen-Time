# Brick Screen Time

A DIY, near-free "brick" for your phone: tap a 3D-printed NFC block to lock your distracting apps and websites, tap it again to unlock. It adds one small physical step between you and the doomscroll.

> **Status:** iPhone setup is documented from the Foqos project's own instructions. The Android guide is **untested**.

## How it works

The brick holds a passive NFC sticker (NTAG215). It has no battery and runs no code. It only gives the phone something to detect. A free blocker app does the actual blocking.

| Part | What it does |
| --- | --- |
| NTAG215 NFC sticker | Gets detected when your phone touches it |
| 3D-printed shell | Makes it a durable, memorable "key" |
| Blocker app | Blocks apps and websites, locks and unlocks on tap |

## What you need

- 1 NTAG215 NFC sticker (about 25 mm), [Amazon](https://a.co/d/00w1wipJ)
- A 3D printer, or a printing service, for the shell
- An NFC-capable phone
- A free blocker app (see below)

## Setup

- iPhone: [setup-ios.md](setup-ios.md) (uses [Foqos](https://github.com/awaseem/foqos), free and open source)
- Android: [setup-android.md](setup-android.md) (**untested**)

## 3D model

See [3d-model/README.md](3d-model/README.md) for print settings and how to place the sticker.

## Tips

- Test the sticker **before** gluing it into the shell, then test again after.
- Keep metal away from the back of the sticker, since it can block scanning.
- Don't lock or password-protect the tag, since that can't be undone.
- Keep the brick somewhere you can't reach from your bed or desk.

## Credits

- [Foqos](https://github.com/awaseem/foqos) by Ali Waseem (MIT) does the blocking on iPhone. This project is not affiliated with it.
- The idea comes from the commercial Brick app. This project is not affiliated with it either.

## License

Apache. Customize and make into your own.

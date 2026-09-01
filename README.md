<div align="center">

<img src="assets/icon.png" alt="" width="120">

# PorteroBar

**Your Fermax DUOXME door phone, in the Mac menu bar.**

Live video, two-way audio, one-click door opening and a call history that never expires —
for DUOX PLUS / blueStream video intercoms, on macOS.

[**⬇︎ Download PorteroBar.dmg**](../../releases/tag/latest) · macOS 13+ · Apple silicon &amp; Intel · 2 MB

</div>

---

Someone rings the doorbell and your Mac tells you — with a panel that comes up over whatever you are
doing, a live picture of whoever is standing there, and one big button per door. You can watch, you
can talk to them, and you can let them in without getting up or finding your phone.

It exists because of two limits in the Fermax cloud:

- **The doorbell only lives on one phone.** Fermax allows a single active push token per user, so
  whichever device registered last is the only one that rings.
- **There is no history.** Call photos are kept for about ten days and then deleted for good.

PorteroBar puts the doorbell on a Mac that is already in front of you, and keeps **every call, with
its photo, on your own disk, forever**.

> This is an independent app. It is not made by, endorsed by or affiliated with Fermax, and it talks
> to their cloud the way their own app does — an unofficial API they can change at any time.

## Works with

Any installation you can already control from the Fermax **DUOXME** app (formerly **blueStream**,
also known as *Fermax Blue*) — a **DUOX PLUS** system with a WiFi monitor registered to a Fermax
account. There is nothing to set up on the intercom: PorteroBar signs in to the same cloud the phone
app uses, and offers whatever doors that account can already open.

Built and used daily against a **VEO-XS WIFI** monitor with two entrances (street door and inner
gate). Other DUOXME monitors talk to the same cloud and should behave the same way, though they have
not been tested here.

It needs an internet connection, and that is not laziness: the door station **exposes nothing on the
local network** — a full TCP scan finds no open ports, and there is no mDNS, SSDP, SIP or ONVIF. It
is a purely outbound client of the Fermax cloud, so the cloud is the only way in, for this app
exactly as for the official one.

## Install

1. **[Download `PorteroBar.dmg`](../../releases/tag/latest)**, open it, and drag PorteroBar into
   `Applications`.
2. The app is **not notarised**, so the first launch on a new Mac is refused: open
   **System Settings → Privacy & Security**, find PorteroBar near the bottom and click
   **"Open Anyway"**.
3. Click the door icon in the menu bar → **Settings**, and sign in with the Fermax DUOXME account
   **for this Mac** (see below). Give it 15–20 seconds: it registers for push before it can hear a
   doorbell.
4. Say **yes to notifications** when macOS asks. PorteroBar plays its own sound and shows its own
   panel either way, but the notification is what carries the visitor's photo and the Open buttons
   when you are away from the screen.

From then on it updates itself: new versions are published here, and PorteroBar downloads, verifies
and installs them on its own — never in the middle of a call.

### One Fermax account per Mac

**This is the one thing worth getting right.** Fermax allows one active push token per user, and that
limit applies across devices: two Macs sharing an account steal the doorbell from each other, and so
does the DUOXME app on your phone.

In the DUOXME app, invite one guest user per Mac and sign each Mac in with its own. Most mail
providers let you do this without new mailboxes, by adding a suffix to your own address —
`you+imac@example.com`, `you+macbook@example.com`. Blue allows 1 administrator + 5 guests, up to 8 devices. Because
the door-opening registry records who opened, your history also ends up telling you *which Mac* let
someone in.

## What you get

**When someone rings**

- A **call panel** over everything else, top right, with a large picture and **one big button per
  door**. The door they are actually calling from gets the big button; the others stay as a discreet
  alternative.
- **Live video** of whoever is at the door, a second or two after the bell. This matters more
  than it sounds: the Fermax cloud does not publish the visitor's photo *until they hang up*, so the
  live stream is the only way to see someone while they are still standing there.
- **Two-way audio**, as two switches that are both closed until you open them: *Listen* and
  *Microphone*. Nothing opens on its own, and an open microphone always shows a red badge. Answering
  hands the conversation to this Mac, so the phone and the indoor monitor stop ringing.
- **It really makes a noise.** The sound comes from the app itself, not Notification Center, so it
  works even if macOS has notifications for PorteroBar switched off. Choose the sound in Settings.
- **Open from the notification** without bringing the app forward.

**The rest of the time**

- **A history that does not expire**, with full-screen photos you can save or copy — including calls
  Fermax has long since deleted. A background sweep archives every photo still in the cloud before
  it goes.
- **See the door without waiting for the bell**: turn the entrance camera on from the menu, one
  button per camera.
- **Armed auto-open** — "open the next call for the next N minutes", single use, capped at four
  hours, because it is a street door opening by itself.
- **Quiet hours**, so the bell does not wake the house.
- **Run a macOS Shortcut on ring**: turn on lights, save a frame from another camera, pause the music.
- **Rehearse a call** to check sound, panel and quiet hours. The rehearsal opens nothing.
- **A safety net you never see**: on top of push, PorteroBar checks the cloud call registry every
  20 seconds, so a push that is lost or unreadable still becomes a ring — 20 seconds late at worst.

## Automation

Anything that can open a URL — Shortcuts, Siri, Raycast, Stream Deck, `open` in a terminal — can
drive it:

| URL | What it does |
|---|---|
| `porterobar://open?door=GENERAL` | Open a door (`GENERAL` inner gate, `ZERO` street) |
| `porterobar://camera` | Turn the entrance camera on and show the live panel (`?door=` for a specific one) |
| `porterobar://simulate` | Rehearse a call (`?door=ZERO` for a specific one) |
| `porterobar://history` · `porterobar://photo` | Open the history · the last photo, full screen |
| `porterobar://settings` · `porterobar://popover` | Open Settings · the menu panel |

`porterobar://open` deliberately requires a door: there is no "open the first one", because the first
one is the street.

## Your data

PorteroBar has no server of its own. It talks to **Fermax's cloud** (to see the doors, open them and
fetch photos) and to **Google's push service** (to receive the doorbell — the Fermax protocol
requires it). Nothing else, and nothing goes anywhere near the author.

Everything it keeps lives in your home folder:

| What | Where |
|---|---|
| Photos, call history, deletions | `~/Library/Application Support/PorteroBar/` |
| Fermax credentials and push keys | `…/PorteroBar/secrets/`, a `0600` file readable only by you |
| Preferences | `UserDefaults` |
| Diagnostic log (no secrets, ever) | `~/Library/Logs/PorteroBar/portero.log` |

To be straight about it: the credentials file is **plain JSON, not the Keychain and not encrypted**.
The app is ad-hoc signed and updates itself, so every build has a different signature — and a
keychain item's access is tied to the signature that created it, which means after every update the
new build would need you to approve a dialog just to hear the doorbell. File permissions are the
protection. If that trade is not one you want, this is the paragraph that tells you so before you
install.

### Deleting is local

Your history and the Fermax cloud's call list are two separate lists.

Deleting a call here removes it **from this Mac only** — the cloud, your phone app and the door
station are untouched, and the cloud keeps listing it until its ten days are up. There is no Trash
and no undo, and past those ten days your Mac holds the only copy of that photo. (It does not come
back, either: PorteroBar remembers what you deleted so its own safety-net poll cannot resurrect it.)

## If something goes wrong

Every ring is written to `~/Library/Logs/PorteroBar/portero.log`, along with what Fermax actually
sent. That file answers most questions before any guessing starts.

| Symptom | Usually |
|---|---|
| Someone rang, the Mac said nothing | The account is signed in **somewhere else** — a phone, or another Mac — and took the push. One account per Mac. |
| Nothing works right after signing in | Registering for push takes 15–20 seconds. The menu panel shows a green dot once it is actually listening to the doorbell. |
| `invalid_client` when signing in | The OAuth `Basic` needs updating (Fermax rotates it); it is editable in Settings. |
| `invalid_grant` when signing in | Wrong password — a different error from the one above, on purpose. |
| No picture, just the spinner | Live video is switched off in Settings. |
| "The intercom is already in a call" | Someone else is on it right now; the entrance camera cannot be borrowed mid-call. |
| "The cloud never stored this photo" | Fermax listed the call but saved no image. Not much to be done. |
| macOS asks about **Local Network** | Video looking for the short path. Deny it if you like — it still works, via Fermax's relay. |

## Related projects

- [`bvis/fermax-blue-hass`](https://github.com/bvis/fermax-blue-hass) — the same Fermax cloud API
  from **Home Assistant**, in Python. If you want the intercom in a smart-home dashboard rather than
  a Mac menu bar, start there.
- Fermax publishes **no public API**. Both projects work by speaking the mobile app's own protocol,
  which means either can break the day Fermax changes something.

## Licence

PorteroBar is **MIT-licensed** — see [`LICENSE`](LICENSE). Use it, change it, build on it; MIT asks
only that the copyright notice travels with it. The source repository is still private, so for now
the licence covers the build published here and the documentation in this repository.

MIT also disclaims all warranty, which is worth repeating in plain words because this app opens a
street door: **there is no warranty of any kind.** Use it if it is useful to you, and do not rely on
it for anything where a missed doorbell, or a door that fails to open, actually matters.

The live video and audio is built on other people's work: `mediasoup-client`, `socket.io-client` and
their dependency trees — 21 packages under the MIT and ISC licences. Those licences require their
copyright notices to travel with every copy, so
[**`THIRD-PARTY-NOTICES.txt`**](THIRD-PARTY-NOTICES.txt) reproduces all of them in full, and the same
file ships at the top level of the DMG and inside the app bundle.

Fermax, DUOX, DUOXME and blueStream are trademarks of Fermax Electrónica. Mac and macOS are
trademarks of Apple Inc. This project is not affiliated with, endorsed by or certified by either.

## Reporting problems

Open an [issue](../../issues). The useful attachment is `~/Library/Logs/PorteroBar/portero.log`: it
holds no credentials, but it does name your doors and the times people rang, so redact whatever you
would rather not publish.

The source code lives in a private repository; this one exists to hand out the builds.

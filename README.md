# TV Sound EQ

A small equalizer for **Android TV and Google TV** that changes the sound of the **whole TV**, including YouTube,
streaming apps, music apps and live TV, not just one app. It's made to be driven with the remote.

![Main screen](docs/main.png)

## Features

- **10-band equalizer** (31 Hz – 16 kHz) with a live curve. Press OK on a slider to grab it, Up/Down to move it 1 dB,
  and OK or Back to let go.
- **13 presets:** Flat, Bass boost, Vocal / Dialogue, Treble, Night / Loudness, Movie, Music, Rock, Pop,
  Jazz / Acoustic, Classical, Sports, Small speakers.
- **Bass, Preamp and Balance** controls. **Auto preamp** lowers the level just enough that boosts never clip.
- **Limiter** stops harsh clipping, and **Auto volume** evens out loud ads and quiet dialogue.
- **Your own presets:** save the current sound under a name. Long-press OK on a ★ preset to rename or delete it.
- **Presets for each app:** for example, Movie whenever SmartTube opens and Music for your music app.
- **Pop-up while watching:** pick a spare remote button (such as Info). Press it to show the current preset, and
  press again to step through presets without leaving your video.
- **Comes back on by itself** after the TV restarts.
- **Updates in the app:** the Updates button checks this page for a new version.
- Tiny, at about 60 KB, with no ads, tracking or account.

![Save your own preset](docs/save.png)

## Install

1. On the TV, open **Downloader** and enter the code **5116762**, or this link:
   `https://github.com/dracxt/tv-sound-eq/releases/latest/download/TvSoundEq.apk`
   Both always give the newest version. You can also download `TvSoundEq.apk` from the
   [latest release](https://github.com/dracxt/tv-sound-eq/releases/latest).
2. Install it. Allow "install unknown apps" for the app you used to download it, if the TV asks.
3. Open **TV Sound EQ** and switch **Effect** on.

### Turn on the Accessibility service (recommended)

**Settings → Accessibility → TV Sound EQ → On.** This lets the app:
- switch presets for each app (Apps → Auto switch),
- show the pop-up when you press your chosen button (Apps → Pop-up button → press the button), and
- switch the EQ back on after the TV restarts. Some TVs don't let apps start at boot any other way.

The service only watches which app is open and the one button you chose. It doesn't read what's on screen.

## Requirements

- Android TV / Google TV on Android 9 or newer.
- Works with the TV's own speakers and with sound from the headphone or line-out jack. Sound sent untouched to a
  soundbar or receiver (HDMI ARC passthrough, Dolby/DTS bitstream) can't be changed by any app.

## Updating

Press **Updates** in the app. It downloads the new version from this page, checks it is the exact file published
here (size and SHA-256), and asks Android to install it. Your settings are kept.

<p align="center"><img src="pics/icon.png" width="128" height="128" alt="the fermata icon"></p>

# fermata

a daw for windows, written in rust. by [holdonquietly](https://holdonquietly.com/fermata/)

![the fermata window in the light theme, with a pencil drawing behind the playlist](pics/fermata-window.webp)

<sub>u can put any pic behind it. this drawing isnt mine and doesnt come with the app, if u know who made it tell me</sub>

## download

**[get fermata for windows](https://github.com/dwindles/fermata/releases/latest/download/fermata-win-Setup.exe)**

run it n it installs itself, no admin needed. it updates itself after that. if u dont wanna install anything, grab `fermata-win-Portable.zip` from the [latest release](https://github.com/dwindles/fermata/releases/latest) n unzip it.

the app isnt signed, so windows will say it doesnt know it. hit more info, then run anyway.

this is an early version, so save often n keep a copy of anything u care about.

## what it does

- **channel rack**: every step gets its own volume, pan, note, chance n repeats, and each sound can loop at its own length
- **piano roll**: stamps chords, marks the notes in ur scale and shows the other sounds behind the one ur on
- **playlist n mixer**: 10 effect slots on every track plus an eq
- **plugins**: loads vst2, vst3 n clap, the old 32 bit ones too
- **fl studio projects**: opens flp files, plus the zip n zlp ones with the sounds inside
- **drum kits**: pick a folder n it sorts the kicks, snares, hats and 808s for u
- **sounds**: trim, fade, stretch, pitch, slice or reverse em. ur file never gets changed
- **built in**: a synth, drums and 17 effects. it plays soundfonts too
- **saves as**: wav, mp3, flac or midi
- **windows**: pull any panel out n put it on another screen
- **themes**: 22 of em, most with a light n a dark side, or make ur own

| | |
|---|---|
| ![the channel rack](pics/fermata-rack.webp) | ![the piano roll](pics/fermata-roll.webp) |
| ![the mixer](pics/fermata-mixer.webp) | ![the dark theme](pics/fermata-dark.webp) |

## good to know

- 64 bit windows only. its only been run on one windows 11 pc so far
- fl studios own instruments dont come with a project, so those parts get the closest sound fermata has
- saving mp3 n flac needs [ffmpeg](https://ffmpeg.org/) on ur pc
- the first time u open it, it looks thru ur plugin folders. that can take a few minutes
- it asks holdonquietly.com if theres a new version. it sends the version u have n a random number the installer made up, nothing about u or ur projects. u can turn that off in settings

## how its made

its written in rust. the window is drawn with [egui](https://github.com/emilk/egui) n [wgpu](https://github.com/gfx-rs/wgpu) on direct3d 12, sound goes thru [cpal](https://github.com/RustAudio/cpal). every open source part it uses is listed in `Other licences.txt`, which comes with the app.

this repo is js the downloads for now, the code isnt up.

## the name

a fermata is the sign over a note that means hold on.

---

vst is a trademark of steinberg media technologies gmbh. fl studio is a trademark of image-line. fermata isnt made by either of em.

found a bug? [open an issue](https://github.com/dwindles/fermata/issues) n say what u were doing when it happened.

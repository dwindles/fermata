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

- **channel rack**: every step gets its own volume, pan, note, chance n repeats, and each sound can loop at its own length. ur audio shows up in there too
- **sidechain**: pick the kick n the 808 gets out of its way, one click. threshold, knee n ratio r right there
- **key matcher**: hears what key ur sample is in n moves ur melodies into it. it can write down the chords or the melody too
- **parts from notes**: turns a melody u already have into chords, a bass line, harmonies or an arp, n u pick the rhythm
- **piano roll**: stamps chords, marks the notes in ur scale and shows the other sounds behind the one ur on. the lock keeps every note in key
- **playlist n mixer**: 10 effect slots on every track plus an eq
- **master presets**: 12 of em, for when the synths get too loud or the song needs to be finished. u can save ur own
- **plugins**: loads vst2, vst3 n clap, the old 32 bit ones too. they all sit in one window n each gets a pic once uve opened it. ur typing keys play em
- **fls own plugins**: if u have fl studio, its synths n effects load in here too
- **fl studio projects**: opens flp files, plus the zip n zlp ones with the sounds inside. it can save ur project as an flp too
- **ableton sets**: opens als n alc files. thats new, so tell me if one looks off
- **drum kits**: pick a folder n it sorts the kicks, snares, hats and 808s for u
- **tempo n key**: finds the bpm n key of ur samples n fits em to the project
- **chopping**: finds the loops in a song, cuts em up n u play the pieces on ur keyboard
- **songs from links**: paste a youtube, soundcloud or bandcamp link up top n get it as a wav or mp3, or right in ur song. only take what ur allowed to use
- **flips**: 14 distortion vibes for sampling, like crushed tape n blown speakers
- **sounds**: trim, fade, stretch, pitch, slice or reverse em. ur file never gets changed
- **built in**: a synth w an arpeggio, drums and 18 effects. it plays soundfonts too
- **saves as**: wav, mp3, flac, midi or flp
- **windows**: pull any panel out n put it on another screen
- **discord**: ur friends see what ur doing, the tempo n the key. u can turn it off
- **themes**: 22 of em, most with a light n a dark side, or make ur own

| | |
|---|---|
| ![the channel rack](pics/fermata-rack.webp) | ![the piano roll](pics/fermata-roll.webp) |
| ![the sidechain](pics/fermata-sidechain.webp) | ![the key matcher](pics/fermata-key.webp) |
| ![the master presets](pics/fermata-master.webp) | ![chords n a bass line made from a melody](pics/fermata-parts.webp) |
| ![the mixer](pics/fermata-mixer.webp) | ![the dark theme](pics/fermata-dark.webp) |

## good to know

- 64 bit windows only. its only been run on one windows 11 pc so far
- fls own plugins only work if fl studio is on ur pc, they dont come with fermata. dashboard, fl mobile n sakura only run in fl itself. with no fl those parts get the closest sound fermata has
- when u save as an flp, fermatas own synths go along as recordings cause fl doesnt have em. ur vsts stay vsts. its new, so check it in fl before u count on it
- if a huge fl project crackles, set fls plugins to fewer in settings, plugins
- saving mp3 n flac needs [ffmpeg](https://ffmpeg.org/) on ur pc, n songs from links need [yt-dlp](https://github.com/yt-dlp/yt-dlp). `winget install yt-dlp.yt-dlp` in windows terminal gets u both. if links stop working one day, run `yt-dlp -U`
- the first time u open it, it looks thru ur plugin folders. that can take a few minutes
- it asks holdonquietly.com if theres a new version. it sends the version u have n a random number the installer made up, nothing about u or ur projects. u can turn that off in settings
- if discord is open, it shows ur in fermata, what ur doing, the tempo n the key. the songs name stays off till u turn it on. settings, discord turns all of it off

## how its made

its written in rust. the window is drawn with [egui](https://github.com/emilk/egui) n [wgpu](https://github.com/gfx-rs/wgpu) on direct3d 12, sound goes thru [cpal](https://github.com/RustAudio/cpal). every open source part it uses is listed in `Other licences.txt`, which comes with the app.

this repo is js the downloads for now, the code isnt up.

## the name

a fermata is the sign over a note that means hold on.

---

vst is a trademark of steinberg media technologies gmbh. fl studio is a trademark of image-line. fermata isnt made by either of em.

found a bug? [open an issue](https://github.com/dwindles/fermata/issues) n say what u were doing when it happened.

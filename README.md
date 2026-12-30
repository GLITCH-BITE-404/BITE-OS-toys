# bite-os-toys

**The toy catalog for [BITE-OS](https://github.com/GLITCH-BITE-404/BITE-OS).**

`bite-toys` is a hub for the fun half of the system — browse it, install what you
want, tweak it, throw it away. This repo is where the downloadable toys live.

Toys bundled on the ISO work offline from `/usr/share/bite-os/toys`. Everything
else comes from here: `bite-toys update` reads `catalog.tsv`, and
`bite-toys fetch <toy>` pulls the matching tarball and checks it against its
published hash before unpacking a single byte.

```
catalog.tsv                    name <TAB> version <TAB> sha256 <TAB> description
toys/<name>-<version>.tar.gz
```

![the hub](docs/hub-commands.png)

> **[How it works](HOW-IT-WORKS.md)** — the toy contract, the catalog, the
> trust model, and how to write your own.
> **[Compatibility](COMPATIBILITY.md)** — which distros, terminals and fonts
> this actually runs on.

---

## Install a toy

```sh
bite-toys update              # refresh the catalog from this repo
bite-toys fetch bitemask      # download it
bite-toys install bitemask    # put it on your PATH as a real command
bitemask                      # run it
```

## Updating the hub itself

The catalog can hand you new toys, but it can't hand you a new hub — so the hub
publishes its own version and checksum in `hub.tsv`, right next to `catalog.tsv`,
and can pull a newer copy of itself over the old one:

```sh
bite-toys --version           # what you're on
bite-toys self-update         # pull a newer hub
```

`bite-toys update` and `bite-toys doctor` both tell you when one is waiting, and
the hub header shows `↑ hub 1.2` while it is.

It refuses rather than guesses. A **checksum mismatch** or a download that
**doesn't parse as bash** is thrown away with the running hub untouched — a
broken hub is the one thing that can't repair itself. The new copy is staged
next to the old one so the final step is an atomic rename, and your previous
version is kept in `~/.cache/bite-os/`. Installing a toy symlinks
`~/.local/bin/<toy>` at the hub itself, so replacing the file keeps every shim
working.

**If pacman owns it, pacman updates it.** A hub at `/usr/bin/bite-toys` came
from the `bite-os` package, and writing over it would work exactly once — until
the next `-Syu` put it back. It says so and points you at `sudo pacman -Syu
bite-os` instead.

Or just run `bite-toys` with no arguments and use the hub.

```
 ██████╗ ██╗████████╗███████╗       ██████╗ ███████╗
 ██████╔╝██║   ██║   █████╗        ██║   ██║███████╗
 ╚═════╝ ╚═╝   ╚═╝   ╚══════╝       ╚═════╝ ╚══════╝
 ░▒▓█▓▒░ // t o y s ░▒▓█▓▒░

  1 INSTALLED   2 GET MORE   3 CUSTOMIZE   4 PREVIEW   5 COMMANDS
```

| key | what it does |
|---|---|
| `1`–`5`, `Tab` | switch tabs |
| `← ↑ ↓ →` | move through the toys |
| `Enter` | run it · install it · open its settings |
| `a` | read what the highlighted toy actually does |
| `k` | show the toy's key list |
| `c` | jump to its settings |
| `x` `x` | uninstall (press twice — it asks first) |
| `u` | upgrade this toy |
| `q` | quit |

---

## The toys

Anything tagged **`⚙ tool`** does a job rather than being a gimmick — same
contract, same hub, it just isn't pretending to be a toy.

### `bitecam` — your webcam, live, as ASCII

Real-time ASCII from your camera at whatever size the window is. ffmpeg captures
and scales, numpy does the pixel→character mapping, so it stays smooth
full-screen.

- `r` records straight to **mp4**, **gif**, or an asciinema **cast**
- `v` publishes it as a **real webcam** — Zoom, Discord and Meet can select it
  (run `bitecam --setup-camera` once first)
- `n` cycles character ramps, `c` flips truecolour/mono, `i` inverts, `m` unmirrors

![bitecam](docs/bitecam.png)

Settings include `charset`, `color`, `fps`, `mirror`, `invert`, `recformat`,
`recdir`, `reccell`. **Needs:** ffmpeg, python-numpy, python-pillow.

### `bitefx` — more effects for your desktop

13 extra effects that show up in the BITE-OS style settings once it's installed.
Hover one there and it plays on a picture of your own desktop.

- **Notifications:** Claws, Laser, Ink, Unroll
- **Lock screen:** Circuit, Neurons, Storm
- **Unlock:** Bite, Slash, Strike (opens onto your real desktop from 1.1-48)
- **Popups** (serpantinum): Lightning, Traces, Smoke

![bitefx](docs/bitefx.png)

Remove it and everything goes back to the normal effects. It's only shaders and a
list of names, so there is nothing running in the background, and a broken one
just doesn't show. Needs BITE-OS 1.1-45 or newer. If you had 1.0, log out and back
in after upgrading.

### `bitemask` — covers your face, and profiles it like you're being tracked

Finds your face in the webcam feed and refuses to show it. `b` cycles how it's
covered:

| mode | what it does |
|---|---|
| `bar` | the black REDACTED strip |
| `eyes` | anonymity strip across your eyes only |
| `visor` | a glowing band |
| `vanish` | learns the room behind you and paints it back over your head |
| `mosaic` / `blur` | pixelation / softening |
| `glitch` | tears the colour channels apart |
| `static` | punches a hole of noise |
| `ascii` | redraws the face as characters |

`vanish` is the strange one — you don't get censored so much as edited out. Give
it a second or two of empty frame to learn the background first.

Press `p` for the **profiler**: brackets, a sweeping scan line, and a dossier
that types itself out beside your head. `TAB` opens a settings panel you can
change anything from without leaving the toy; `w` saves it.

![bitemask](docs/bitemask.png)

It works on **real pixels, not ASCII**, so `v` puts your censored face into a
call as an ordinary webcam, and `r` records to mp4 — set `recshape=vertical` and
it comes out 1080×1920, ready to post. The terminal preview is coarse by nature
(one glyph per character cell); press `f` for a real window at full resolution.

The dossier is a template you write yourself — `{subject}`, `{threat}`, `{geo}`,
`{hash}` and friends get filled in. It is set dressing: bitemask never looks
anything up and makes no network request of any kind.

**Needs:** ffmpeg, python-opencv, opencv, python-numpy.

### `bitebeat` — whatever you're playing, with synced lyrics

Reads whatever is playing over MPRIS — mpv, Spotify, VLC, a browser tab — and
shows the track with its lyrics sweeping in time, big, karaoke style.

Looks for an `.lrc` next to the audio file first, then your lyrics folder, then
lrclib.net if online lookup is on. Big text is rasterised at runtime, so it
renders Hebrew and any other script just as happily as English.

![bitebeat](docs/bitebeat.png)

`space` play/pause, `←/→` seek, `[` `]` nudge sync, `n`/`p` track, `w` toggles
the audio reaction. The key list sits along the bottom; `?` hides it.

#### Stage mode

Press `s` — or start it with `--stage`, or set `stage=on` — and everything goes
except the line being sung. No title, no progress bar, no spectrum, no key bar.
Float a small transparent terminal over your rice and it becomes a lyric
overlay.

![stage mode](docs/bitebeat-stage.png)

The line is not shrunk to fit the window. Shrinking is what turns a lyric into
mush: thirty characters across a small window leaves a couple of pixels per
letter. Instead the size is taken from the longest **word** — the smallest unit
that has to stay whole — and the line is broken into pages that turn as it is
sung. Fewer words on screen, at a size you can actually read:

```
t=21s          t=27s          t=34s
  Never          run            and
  gonna          around         desert
```

Drag the window bigger and the letters grow with it. One word to a page is
always the biggest the letters can be, but it leaves most of the window empty,
so it takes a second row whenever that costs almost no size — and drops back to
one word at a time when the window is too cramped to afford it.

`glyphs` picks how the letters are drawn:

| value | what you get |
|---|---|
| `auto` | block letters while they fit legibly, text once they would not |
| `block` | big ASCII block letters, always |
| `text` | the terminal's own font — small but perfectly crisp at any window size |

`glyphs=text` is the one for a genuinely tiny lyric window. Block art needs
around thirteen columns per character, so below a certain size it cannot be both
small and legible; the terminal's own font can, because the terminal draws it.

**Needs:** playerctl, cava, python-numpy, python-pillow.

> mpv publishes no MPRIS without the `mpv-mpris` package.

### `biteglyph` `·tool` — any picture, gif or video as ASCII art

The only one with a window. Drop in a png, jpg, gif, mp4 — anything ffmpeg
reads — and tune it live: width, character ramp, contrast, colour, invert.

![biteglyph](docs/biteglyph.png)

Save it as whatever you need:

| format | what you get |
|---|---|
| `png` | a still — this is the one that can be a fetch logo |
| `mp4` | the animation, as real video |
| `gif` | a looping ASCII gif |
| `txt` | raw ANSI you can `cat` |
| `cast` | asciinema replay, selectable text |

**Background removal has three tiers:** it trusts the file's own transparency
when there is one, flood-fills a flat backdrop inward from the corners (ideal
for logos and icons), or falls back to OpenCV's foreground extraction for
photos — a good guess, not a perfect matte.

**"Use as fetch logo"** drops a cut-out png into `~/.config/glitch/icons`,
which is the pool `glitch-fetch` rolls from, so your terminal starts greeting
you with it. Note a dark source makes dark ASCII — turn contrast up or invert
on for something that reads on a dark terminal.

Every control is also a flag, so it scripts:

```sh
biteglyph laffy.png --out laffy.png --width 140 --charset blocks --cut auto
biteglyph clip.mp4  --out clip.gif  --width 100 --fps 12
```

**Needs:** ffmpeg, qt6-declarative, python-numpy, python-pillow.

### `bitedig` `⚙ tool` — search that goes deeper the further out you go

Fullscreen. Query at the top, space underneath. Each engine is a planet — they
drift past while idle, **swirl into orbit when you search**, and spin the whole
time. Click one to see what it found and which engine it is; unavailable engines
sit greyed out with an `install` button under them.

**`◈ ENTER THIS PLANET ◈`** runs a matrix sequence — falling glyphs, handshake,
decrypt, then the screen blooms green and the page opens for real.

![bitedig](docs/bitedig.png)

Five depths, five different engines.

| depth | engine | what it reaches |
|---|---|---|
| **names** | `fd` (or `find`) | file and folder names |
| **contents** | `ripgrep` | inside text files |
| **media** | `ffprobe` | pictures, audio, video — including their tags |
| **web** | your SearxNG, else open APIs | the open web |
| **onion** | `tor` | Tor-reachable services |

**A depth whose engine is missing shows a red planet and a `get` button.**
Nothing is installed behind your back — it asks, then runs `pacman` for you.

Two things it's honest about rather than pretending otherwise:

- **Public SearxNG instances block API access.** Measured: searx.be serves a
  captcha, searxng.site 403s, priv.au 429s. Point `web_instance` at your own
  and you get real aggregated results; leave it blank and it falls back to
  DuckDuckGo's and Wikipedia's open APIs, which give summaries and articles
  rather than a ranked page of links.
- **`onion` is a curated list, not a crawler.** SecureDrop, Ahmia, archives —
  the services people have an actual reason to reach. A general onion index
  mostly surfaces markets and stolen data, which isn't worth building. Nothing
  goes over Tor without a confirmation, and Tor must be installed first.

```sh
bitedig "wolf" --depth names,contents --root ~/projects
bitedig "cachyos" --depth web
bitedig --engines            # which depths are ready, what's missing
```

**Needs:** qt6-declarative, python. Everything else is per-depth and optional.

### `bitemuseum` — your machine's history as an exhibition

Turns your own disk into a museum. Opens on a title card, then walks through
chapters: the day the machine was installed, the oldest files you still own,
your earliest photos shown for real, the first sites you ever visited, the
heaviest things you're carrying, and what you've forgotten.

`T` starts a guided tour that advances on its own every 7 seconds so you can
film it hands-free. `Enter` opens the real file, `F` opens its folder.

![bitemuseum](docs/bitemuseum.png)

Strictly read-only. Browser history stays hidden until you press `B`.
**Needs:** qt6-declarative, python.

### `biteprank` — a prank link you send, that goes off on their screen

Not a prank you run on your own machine. `biteprank` forges one self-contained
web page and hands you a link to send someone. Everything happens inside their
browser tab, which means it cannot touch a file, install anything, or survive
the tab closing.

![biteprank](docs/biteprank.png)

**The link does not open on a wall of red text.** It opens as something
ordinary — and the scene erupts out of whatever they press.

| bait | what they see first |
|---|---|
| `video` | a message with a blurred clip, a play button and a caption you write — default *"is this you?? 😭 look at 0:14"* |
| `photo` | a photo blurred out with **tap to reveal** over it |
| `folder` | a shared folder, three believable files, an **Open** button |
| `none` | no disguise — straight into the scene |

That disguise isn't decoration. A browser refuses fullscreen and refuses to make
any sound until the visitor has *deliberately* clicked something, so the bait is
what earns the one click that makes everything else work.

![what the link opens as](docs/biteprank-bait.png)

Nothing in that screenshot is fixed. The name next to the avatar is `-u`, the
line under the clip is `-t`, and `__NAME__` inside it becomes whoever you aimed
it at — the interactive run asks you for both, and blank just falls back to the
defaults shown here. That is the whole page until they press play; the scene you
picked runs *after* that click, and the reveal comes after the scene.

```sh
biteprank                                    # pick a scene, a bait and a delivery
biteprank trace                              # forge it with your defaults
biteprank make -s ransom -n Yuval -b video -H tunnel
biteprank list --full                        # what all fifteen actually do
```

#### Why it lands

`trace`, the flagship, prints a column of facts about whoever opened it — and
they are all **true**: their public address, the city it resolves to, their
carrier, their browser and OS, their screen, their timezone, their exact battery
percentage ticking down as they watch. Once those land, the fake half underneath
— a directory listing and a 4.2 GB upload bar — is believed too. No exploit,
just theatre with a few honest sentences in it.

The scenes that imitate an operating system are built to **match** it, not to
look cool. There is no CRT filter over them — that is opt-in, because a
scanlined BSOD is a poster of a BSOD.

| scene | what it actually is |
|---|---|
| `bsod` | Segoe UI on the real `#0078D7`, thin sad face, percentage that sticks and jumps, and the QR block beside the support text — with the failing module named after their *actual* browser |
| `format` | an elevated Command Prompt: real title bar, real build banner, the `system32` prompt, and `format.com`'s own capitalised warning |
| `update` | the five-dot Windows spinner, built properly, stuck at 99% for seven seconds before it gives up and starts undoing changes |
| `panic` | a bare console — grey on black, no filter, and the cursor stops blinking at the end, because a panicked kernel stops updating the screen |

The rest are the stylised ones: forty-five wandering cursors, a screen that
shatters from a random impact point, a battery that drains from wherever theirs
really sits, and a calm paragraph that decays into `MEMORY FAULT`. `format`, `ransom` and `webcam` are marked **spicy** — they read as
genuinely real to people who have actually been hacked. Aim carefully.

`bitten` is the opposite: no scare at all. It shows the same real fields and
closes by pointing out that every site they visit can already read all of it.
A prank that ends as a privacy demo.

#### Sending it

| delivery | what you get | needs |
|---|---|---|
| `tunnel` | a public link that works anywhere, and dies when you `Ctrl-C` | cloudflared |
| `local` | a link only reachable on your own Wi-Fi | — |
| `github` | a permanent link on GitHub Pages | git + `ghrepo` set |
| `file` | a `.html` on disk — for testing on yourself, **not** for sending |  — |

Nothing is a dependency of the toy, only of one particular way of sending, so
`biteprank list` never demands a package. Pick a delivery you don't have the
tool for and **it offers to install it** — say no and it prints the deliveries
that work right now instead.

The link is copied to your clipboard, and printed as a QR code for handing a
prank to someone's phone across a table.

![forging and sending it](docs/biteprank-send.png)

#### Watching it land

With `tunnel` or `local` your terminal becomes a live feed:

```
  ● 14:04:59  opened the link                   · 81.218.44.207 · Chrome on Android
  ● 14:05:00  took the bait — scene is running  · 81.218.44.207 · Chrome on Android
  ● 14:05:01  reached the GOTCHA                · 81.218.44.207 · Chrome on Android
```

#### What it will not do

- **No bait or scene ever asks for a password, a login, or a payment.** That
  stops being a prank and starts being phishing.
- **None of them imitate a real company** — no logos, no brand names, no
  lookalike domains.
- **Nothing about the visitor is stored anywhere.** The geo lookup happens in
  their tab and the answer never leaves it. The one thing that travels is a
  single word per stage, back to the little server in your own terminal, holding
  no data beyond the request that server already saw. It is never written down
  and dies with the link.
- **`ESC` ends any scene instantly**, and every single one resolves to the same
  reveal: a big **GOTCHA** and a plain sentence saying nothing happened and
  nothing was taken — including telling them about that ping.

![how every scene ends](docs/biteprank-gotcha.png)

The name and the line under it are your `brand` and `tagline` — that is the part
that tells them it was you. Only the small "made with biteprank" credit is fixed.

A prank someone can't escape, or can't tell was a prank afterwards, is just
being mean to somebody.

**Needs:** nothing to run. `cloudflared` for a public link, `qrencode` for the
QR, `git` for GitHub Pages.

---

### `letterbite` — a letter you send, that opens on their screen

`biteprank`'s machinery pointed the other way. Same envelope, same tunnel, same
live feed in your terminal — and everything above that layer different, because
the two are trying to make somebody feel opposite things.

You do not build a letter here. You pick one and cast it. That distinction is
the whole design: anybody handed a form with six fields produces something that
reads like a form was filled in, and a letter that reads like a form is worse
than no letter. A section is a shelf of finished pieces, each one already
directed — the timing, the order, what holds still and what moves — and what you
supply is their name, your name, a few lines, and whatever else that piece asks
for.

```sh
letterbite                  pick a shelf and a piece, step by step
letterbite birthday         straight into that shelf
letterbite make -s candles -n Yuval -a 19 -e balloon -H tunnel
```

| shelf | pieces |
|---|---|
| `birthday` | `candles` `unwrap` |
| `love` | `ink` `polaroids` `more` |
| `thanks` | `receipt` |
| `sorry` | `unsent` |

**`candles`** — a cake in a dark room with one candle for every year, and it asks
them to blow. It means it: the page listens on the microphone, calibrates
against the room first so it works in a noisy kitchen and doesn't fire on
nothing in a silent one, and the flames lean on the real level before they go
out. There's a tap button beside it that's exactly as valid, and nothing is ever
asked for until somebody presses the button that says what it's for.

![letterbite](docs/letterbite.png)

**`ink`** — the letter written out in front of them by a pen that is actually
there. Each character soaks in from a blur the way ink does, rather than
snapping on like a terminal, and the nib is placed on the character's own box so
the hand and the writing can't drift apart. The pen lifts before the signature,
because a signature doesn't arrive at the speed of a sentence.

![ink](docs/letterbite-ink.png)

**`more`** — the argument about who loves who more, rigged so they lose it. A
scoreboard: their name on one side, yours on the other. It plays two rounds by
itself first, because a board they haven't watched move is just a button, and a
board they've watched do the same thing twice is a dare. Then it hands the
button over — tap it, or hold it down and their number runs while the note
climbs a semitone a press. None of it matters: your side is recomputed from
theirs plus one every single time, so there's no press that draws and none that
wins. On the fifth the two numbers land level and hold there for most of a
second, which is the only moment they're winning and is a lie. On the eighth it
stops fighting — your side runs away from them and settles on ∞, because a
number one bigger is still a number they can picture catching, and that one
isn't. The only button left on screen is the one that gives in, and they have to
press it themselves; that press comes back down the tunnel as the one reply a
static page can make. The final score follows the letter down the page.

Pictures are optional here and change what pressing *is*: pass them with `-p`
and every press pins one up behind the board, on a ring that keeps the middle
clear, so the argument uncovers them one at a time. `argue_lang` in settings
puts the piece in Russian, or in Russian with the English underneath — for when
it isn't your first language and you'd rather not pretend it is.

![more](docs/letterbite-more.png)

**`unsent`** — the drafts, and then the one that goes. A composer at the bottom
of an empty thread types a line out, holds it long enough to be read, and then
takes it back one character at a time. Then another. Then another. Only the last
line is ever sent, and it should be the shortest — the default set ends on three
words. The deleting is the apology, and it has to be watched rather than
summarised: an apology that arrives fully formed is a paragraph, and everybody
has had a paragraph. What nobody gets to see is the ones written first. So the
backspacing runs slower than the typing, which is also true of the real thing,
and every draft is held at full length before it goes, because a line erased
before it can be read never existed. Pass your drafts with `-l`; the last one is
the one that sends. No confetti on this one, and the drafts never use their name
— somebody being apologised to by name in the middle of the apology is being
handled.

![unsent](docs/letterbite-unsent.png)

**`polaroids`** drops their real photographs onto a table, crooked, overlapping
and pushable with a finger. A neat grid would read as a gallery and a gallery
reads as a website, so the pile is deliberately untidy. The last card lands
**face down** with nothing on it — that's the one that says *turn me over*, and
what's written on the other side is the actual letter. The pictures are the
envelope; the letter is on the back of the last one.

![polaroids](docs/letterbite-polaroids.png)

**`unwrap`** is a wrapped box whose paper comes away where they drag their
finger — one masked rectangle whose mask is a path that grows, so it stays
smooth on a phone, with the ragged edge jittered into the geometry rather than
filtered on top of it. **`receipt`** prints a till roll out of a slot at the top
of the screen, itemising everything somebody did and never mentioned.

![receipt](docs/letterbite-receipt.png)

The envelope is not decoration. A browser refuses sound and refuses fullscreen
until the visitor has deliberately touched the page, so without one the music
never starts — and a letter already on screen when the tab opens has no moment
in it. Somebody has to open it. So: a wax seal that cracks, a ribbon that comes
off, a balloon that pops, a card that opens on its spine.

![the arrival](docs/letterbite-arrive.png)

Nothing is ever asked of the reader — no name box, no login, no email field,
nothing to install, and nothing about them stored anywhere. Sent by tunnel or
over your own Wi-Fi you get a live feed in your terminal (*opened the link ·
opened it · is reading it · read it to the end*), and the closing card tells them
that happened and hands them a button to answer it with, which is the only reply
a page with no back end is capable of.

Unlike its sibling it does **not** swallow refresh, right-click or the context
menu. A page pretending to be a crash can't afford to be caught being a page;
nothing here is pretending. Reload it, read the source, save it, keep it.

The handwriting is embedded rather than named, because naming it doesn't work:
`cursive` resolves to DejaVu Sans on most Linux desktops and to nothing at all
on Android — the two platforms these links actually get opened on. One woff2
(Caveat, OFL, licence shipped beside it) goes into the page as base64. Pictures
are the one departure from `biteprank`'s no-external-bytes rule: `-p` takes
files, globs, `https://` links or a pasted `data:` URI, and inlines all of them
as data URIs, downscaled first, so the letter stays a single file that opens out
of a Downloads folder with the network off. Two kinds of link that aren't
pictures get resolved rather than refused, because they're the two people
actually paste: a search result (`google.com/imgres?…`, and Bing's and Yandex's
equivalents) carries the real address in its own query string, and a share page
names it in the same preview tags a chat app reads to draw a link card. A link
is resolved at forge time and
what lands in the page is the bytes — never an `<img src>` pointing at somebody
else's server. So the letter still works when the link rots or the album goes
private, it still works offline, and opening it doesn't tell whoever hosts that
picture where it was opened and when.

**Needs:** nothing to run. `cloudflared` for a public link, `qrencode` for the
QR, `git` for GitHub Pages, `imagemagick` or `python-pillow` to shrink pictures.

---

### `bitewrite` — a page where every letter lands like the launcher's

The launcher's search box is the most satisfying thing in the shell to type
into, and it only ever holds one short line. This is that box turned into a
whole page, and then into five things to do with it.

```sh
bitewrite      opens the window — F1 write · F2 notes · F3 code · F4 lyrics · F5 speed · F6 settings
```

![bitewrite](docs/bitewrite.png)

**WRITE** is the page. Every letter is its own object: by default it uses the
launcher's exact pop — grows in from a third of its size with the same OutBack
overshoot, rises ten pixels, fades in over 140ms — lifted straight from
serpantinum's `Input.qml` rather than imitated. Type into the middle of a line
and everything after it springs aside; a word that stops fitting hops down to
the next line. What you wrote is still there next time you open it.

**NOTES** keeps as many notes as you like, each saved as you type and titled by
its first line, with a list beside the page — Ctrl+N for a new one, Ctrl+K to
find one, Alt+↑↓ to switch.

Hebrew and Arabic run **right to left**, in every mode: an English word or a
number inside a Hebrew line still reads correctly, brackets face the right
way, and Chinese, Japanese and emoji take two cells. Each paragraph picks its
own direction, or the settings pin one.

**CODE** is a folder, not a page. Your files run down the side — as many as you
like, each with a name you chose, saved as you type — and Alt+↑↓, Ctrl+K or a
click moves between them; Ctrl+N makes one, Ctrl+E renames one, Ctrl+Shift+Del
throws one away. **A file's ending is its language**: rename `page.js` to
`page.html` and Ctrl+Enter stops running it and starts drawing it. **Line
numbers** run down the side of the page (settings → line numbers). A `/` in a
name makes a **folder** — `site/index.html` — and `+ folder` or Ctrl+Shift+N
makes one; click a folder to fold it. NOTES has folders too (Ctrl+E moves a
note into one).

**Ctrl+D shows what changed**, the way any editor does: this file against the
last version you ran — kept beside it, so it survives a restart — or against
another of your files, line by line with old and new line numbers, `+` and `−`,
and Tab to jump between changes.

**Ctrl+I installs** what you made: it lands in `Documents/bitewrite`, folders
kept, and a `.py` or `.sh` is also dropped into `~/.local/bin` without its
extension and made executable, so its name is a command. Works for notes too.
**Ctrl+Shift+I installs everything** — every file and every note in one go. It runs
whatever you wrote, in **JavaScript** (inside the window),
**HTML** (drawn inside the window too), or **Python** and **Bash** (in your
terminal). **Ctrl+Enter** runs the text on the
page — broken code doesn't run and says so, valid code does,
and the header tells you which as you type. Start from a blank page (Enter
indents after a `{`, a `}` steps back out), or type one of ten programs over its
faint ghost — 32 of them, from easy to extreme: matrix rain, a spinning cube,
boids, metaballs, a mandelbrot dive, doom fire, the spinning ASCII donut — or
press **⏭ finish code** to skip the typing and go straight to changing it.
Programs can be **played**: while one runs, the keyboard and the mouse belong
to it (`keys`, `mouse`, `onKey`, `onClick`), and only Esc or the stop button
bring you back. There are games — snake, pong, flappy dot, a swarm that chases
your mouse, a paint program. Long lines scroll the page sideways instead of
running off the edge. A JavaScript program defines `frame(t)` and draws with
`ctx`; drop your own `.js`, `.py`, `.sh` or `.html` into
`~/.local/share/bite-os/bitewrite/snippets`.

**HTML gets a browser that isn't one.** No browser is started, nothing is
opened, no network is touched: the tabs, the address bar, the loading sweep and
the status line are drawn by the toy, and each page is Qt's rich-text engine,
which reads a real subset of HTML and CSS. Headings, paragraphs, lists, tables,
links, quotes, colours, fonts and page backgrounds land; scripts, canvas,
video, forms, flexbox and grid don't — and rather than drop them quietly, the
status line **counts them out loud** (`not drawn: script ×2 · canvas · flexbox`).
It holds **as many pages open at once as you like**: every Ctrl+Enter sends what
you just wrote to a new tab, so the last dozen things you tried are still there
to flip between, and Esc only puts the browser away — the tabs are waiting when
you run the next one. **Ctrl+T** opens the start page, which lists every page
this machine has — your own files first, the samples under them — and a link
from one page to another really goes there, **by the name you gave it**, with
its own history per tab, so ‹ and › mean something. Two files that link to each
other browse like a small site; every visit, reload, back and forward asks the
file again rather than showing the copy it kept, so a page you changed in the
editor is the page you see here. A link to the outside world
lands on an offline page; a link to a file that isn't here lands on a not-found
page — both written on the spot. Ctrl+W closes a tab, Ctrl+Tab switches, Alt+←
goes back, Ctrl+= / Ctrl+- zoom. Six pages ship to type over the ghost, from a
first heading-and-paragraph to a whole styled article, and they link to each
other. A page that doesn't close its tags doesn't draw, and the header says
which line opened the tag that is still open.

**LYRICS** takes whatever is playing in Spotify, YouTube or mpv (over MPRIS),
or a song from your Music folder, finds its lyrics — next to the file, then
`bitebeat`'s cache, then lrclib.net — and makes them the ghost. In *follow*
the song plays through the line you're on and **waits at the start of the next
one until you get there**, so it never runs off five lines ahead of you. Finish
a line and keep typing and you drop onto the next one on your own. *drive*
plays only while you keep typing; *karaoke* plays straight through and you
race the singer.

**SPEED** is a typing test that isn't a form. Pick 15, 30, 60 or 120 seconds,
∞, or your own time (Tab), and random words, real sentences, hard text with
capitals, numbers and symbols, or your own WRITE page (Shift+Tab). The clock
starts on your first key, and your speed is live at the bottom the whole time —
a rolling figure that glides rather than jumps, accuracy, the clock, a
sparkline. Timed runs end on a results card that keeps your best for every
time/text combination.

In LYRICS and SPEED **every key fills the next letter's slot, and the line never
moves.** A wrong letter stays red where it is and you just carry on — the next
letter is judged against its own slot. Extra letters are refused rather than
shoving the line along, a space mid-word skips to the next word (the skipped
letters stay in their place, in red), and a stray space does nothing. In CODE,
where you're free to write anything, mistakes are counted word by word and the
ghost stays where it is.

**F6** opens the settings, and every one of them applies live while you keep
typing: how letters arrive (launcher, drop, glitch, stamp, spin, float, random),
how they leave (shrink, fall, dust, flick, glitch), colour, caret, sparks, a
combo counter that makes the page edge glow, shake, ripple — and nine sound
packs. `launcher` is the shell's own click at your sfx volume; the rest are
synthesised on first run, nothing sampled: typewriter with a bell on Enter,
thock, bubble, glitch, rain, and `musicbox` and `chiptune`, where every letter
is a fixed note so your words come out as tunes. The wheel scrolls the panel,
Delete puts one setting back, and the last row resets them all.

**Needs:** `qt6-declarative`, `python-numpy` for the sound packs,
`qt6-multimedia` for sound (without it the page still works, silently),
`playerctl` for the lyrics of whatever is playing.

---

## Trying settings before you keep them

The **PREVIEW** tab renders each toy from a built-in sample scene, so nothing
runs until you press Enter and no camera or music player is ever opened for it.

`bitecam` and `bitemask` are **drawn** rather than run. Both already preview
themselves without touching the camera — but they do it with real pixel video,
and real video squeezed into a pane this size turns a 10px dossier into
unreadable coloured mush. So the hub renders the same HUD in characters, at a
size you can actually read, tagged `·mockup` and captioned so it is never
mistaken for a live frame. `bitedig`, `biteglyph` and `bitemuseum` draw
themselves in real windows, so they say why they have no preview instead of
painting an empty pane.

![the preview tab](docs/hub-preview.png)

Press `c` and the picture holds still while you change settings; `Enter` runs it
again with the new values so you can see the difference, and `w` keeps them.
Anything you have not kept is marked `●` and is discarded when you back out —
your config file is not touched until you say so.

## Settings

Every toy's settings live in `~/.config/bite-os/toys/<toy>.conf` and are handed
to it as `TOY_<KEY>` environment variables — a toy never parses configuration
itself.

![the settings screen](docs/hub-settings.png)

```sh
bite-toys config bitemask                 # list them
bite-toys config bitemask cover           # read one
bite-toys config bitemask cover vanish    # change one
bite-toys reset bitemask                  # back to defaults
```

Values are checked against the toy's declared `@choices` and `@range`, so a typo
is rejected instead of being silently ignored at runtime.

---

## Security

`catalog.tsv` is the trust anchor. **A toy is arbitrary code**, so `fetch` checks
every tarball against its published sha256 and refuses to unpack one that does
not match. A toy with no published checksum installs with a visible warning.

`bite-toys remove` never deletes your only copy of a toy — it takes it off your
PATH and tells you where the files are. Deleting them is a separate, explicit
`bite-toys purge`, which asks first.

---

## Publishing a toy

Don't build tarballs or checksums by hand — the point of the packer is that the
catalog and the tarballs can't drift apart:

```sh
bite-toys new mytoy          # scaffold one that already works
$EDITOR ~/.local/share/bite-os/toys/mytoy/run
bite-toys install mytoy      # try it
bite-toys pack --out .       # rebuild every tarball + catalog.tsv
```

`pack` is reproducible — the same toy always produces the same bytes and the
same checksum, so rebuilding doesn't churn the catalog.

### A toy is just a directory

| file | what it is |
|---|---|
| `toy.meta` | `name`, `version`, `desc`, `category`, `exec`, `deps`, plus `usage`, `keys`, `about`, `preview`, `input` |
| `run` | the executable (or whatever `exec=` names) |
| `config.def` | defaults; `#` lines above a key are its help text |

In `config.def`, `# @choices a,b,c` and `# @range 0-10` above a key let the hub
cycle values with the arrows.

`deps=` entries are `cmd`, `cmd:package`, or `py:module:package` — commands are
what the toy needs at runtime, packages are what pacman has to install, and they
are often not the same word. Missing dependencies are offered as a `pacman -S`
on first run rather than crashing.

---

## Docs

- **[HOW-IT-WORKS.md](HOW-IT-WORKS.md)** — architecture, the toy contract,
  checksums, the preview system, and why it is written in bash
- **[COMPATIBILITY.md](COMPATIBILITY.md)** — distros, terminals, fonts, and the
  exact packages each toy needs

## License

GPL-3.0 — see [LICENSE](LICENSE).

BITE-OS, its name and branding are the original work of **GLITCH-BITE-404**
(Raphael Virnik). Forks must keep the credit and stay GPL-3.0.

`// THE SYSTEM BIT YOU`

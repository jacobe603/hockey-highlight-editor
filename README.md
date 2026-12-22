# Hockey Highlight Editor

For hockey parents: turn a game filmed on a GoPro into two videos ready for YouTube:

- **Highlights**: every moment you tagged during the game, cut together.
- **Full game**: the whole game in one file with a chapter for each period and highlight, or a file
  for each period.

You tag the good moments while you watch (with the GoPro Quik app on your phone), then this
program finds those tags, lets you check and fix each clip, makes the video look its best, and
exports both videos. It also writes the YouTube title and description for you, and a prompt to
paste into ChatGPT or Gemini to make a thumbnail.

Everything runs on your own Windows PC. Nothing is uploaded anywhere and there is no account.

![The Review step: each highlight is a clip, with the look adjusted live](docs/images/02-review.jpg)

## Contents

1. [Install](#install)
2. [Before the game: camera settings and mounting](#before-the-game-camera-settings-and-mounting)
3. [During the game: tag the highlights](#during-the-game-tag-the-highlights)
4. [After the game: copy the files](#after-the-game-copy-the-files)
5. [Step 1: open the game](#step-1-open-the-game)
6. [Step 2: review the clips and the look](#step-2-review-the-clips-and-the-look)
7. [Fixing a video that looks wrong](#fixing-a-video-that-looks-wrong)
8. [Step 3: details and export](#step-3-details-and-export)
9. [Upload to YouTube](#upload-to-youtube)
10. [Make a thumbnail with ChatGPT or Gemini](#make-a-thumbnail-with-chatgpt-or-gemini)
11. [Troubleshooting](#troubleshooting)

---

## Install

1. Go to [**Releases**](../../releases/latest) and download `HockeyHighlightEditor-Setup-<version>.exe`
   (about 185 MB).
2. Run it. Windows may show **"Windows protected your PC"**, because the program is not signed
   with a paid certificate. Click **More info**, then **Run anyway**.
3. Click through the installer. It installs just for you, so it does not need an administrator
   password, and it adds Hockey Highlight Editor to the Start menu.

**What you need:** Windows 10 or 11 (64-bit), 8 GB of memory (16 GB is better), and free disk
space for the videos you make: about 1-2 GB for the highlights and 8-10 GB for a full game.
Any graphics card works, or none: the program tests what your PC can do and uses the fastest
option it finds (NVIDIA, Intel or AMD video encoding, or the processor). A PC without a graphics
card for video is slower, especially for the full game.

To uninstall, use **Settings > Apps** like any other program.

---

## Before the game: camera settings and mounting

These are what has worked well for us, filming from behind the net. None are required: the
program works with whatever the camera recorded.

### Camera settings

| Setting | Recommendation | Why |
| --- | --- | --- |
| Resolution / frame rate | **4K, 60 fps** (2.7K or 1080p at 60 also work) | 60 fps keeps fast play smooth. Footage at 120 or 240 fps works too, and is exported at 60. 4K leaves room to straighten the picture without losing detail. |
| Aspect ratio | **16:9** | YouTube is 16:9. Taller ratios (4:3, 8:7) get black bars. |
| Lens | **Wide** | Shows the whole zone from behind the net. |
| HyperSmooth (stabilisation) | **Off** | The camera does not move, and stabilisation only crops the picture. |
| Protune / Pro controls: Shutter | **1/480** at a bright rink, **1/240** at a dim one | A fast shutter keeps the puck and sticks sharp instead of blurred. At a dark rink 1/480 is too dark; 1/240 gives twice the light. |
| Protune / Pro controls: ISO | **Lock it**: set ISO Min and ISO Max to the same value, about **800** at a typical rink, **1600** at a dim one | With ISO on automatic, the camera brightens and darkens the picture as players skate in and out of frame, so the ice "pumps". The program evens most of this out on export, but locking ISO avoids it. |
| Video file names | Leave as they are | The program reads the camera's names (GX010227.MP4 and so on) to put the files in order. |

**Power and storage.** At 4K 60 fps a game takes about **27 GB per hour** of recording, so use a
fast card of 128 GB or more (V30 or faster). A full game is 80-90 minutes of recording; in a cold
rink a battery may not last, so a USB power bank on a short cable is a good idea. The camera
splits long recordings into files of about 25 minutes. That is normal: the program joins them
back up.

### Mounting

- **Behind the net, centred**, so the whole crease and both posts are in view, with the far end
  of the rink visible above the crossbar. Ask the rink first: some have rules about cameras on
  the glass.
- **Pick a clean, clear panel of glass** and wipe your side of it. Smudges and scratches show up
  as haze and streaks across the whole game, and no amount of correction fully removes them.
  Avoid seams between panels and the metal posts.
- **Upside down is fine.** Many mounts hang the camera upside down; the camera records which
  way up it was, and the program turns the picture the right way up for you.
- **Level it.** Check in the Quik app's live preview that the crossbar and the boards look level.
  If it ends up a little tilted, the **Straighten** slider fixes it later, but it costs a little
  of the picture's edges.
- **Check the framing before the puck drops.** The program cannot add back anything that was
  outside the picture.

---

## During the game: tag the highlights

Each time something worth keeping happens (a save, a goal, a big hit), add a **HiLight tag**.
The easiest way is the **GoPro Quik app** on your phone, connected to the camera: tap its
HiLight button while it records. On most recent cameras you can also press the camera's Mode
button while it records, or say "GoPro, HiLight" if voice control is on.

Tag right after the moment, or a few seconds late; don't worry about being exact:

- Each clip starts **7 seconds before** the tag and ends **3 seconds after** it, so a tag
  just after a save catches the shot that led to it. You can change these numbers.
- Tags close together become one clip.
- On the Review step you can move any tag that ended up early or late, and add any you missed.

Stopping and starting the recording between periods is fine.

---

## After the game: copy the files

Put each game in its own folder on your PC, and copy into it everything the camera recorded for
that game, straight from the SD card's `DCIM\100GOPRO` folder (with a card reader, or the camera
plugged in by USB):

- the videos: **`GX01xxxx.MP4`**, `GX02xxxx.MP4`, ... (or `GH...` on older cameras)
- the small preview copies: **`GL01xxxx.LRV`**, ... Copy these too. With them, previews in the
  program are ready instantly. Without them, the program has to make its own previews, which
  takes a few minutes in the background.

Copy the files as they are, without renaming or editing them. The program never changes your
video files.

---

## Step 1: open the game

Start the program and click **Open game folder...** (or drag the folder onto the window).

![Step 1: the game's recordings, with how many highlights each has](docs/images/01-footage.jpg)

The program lists each recording under the period it belongs to, with its length and how many
highlights were tagged in it. It works out the periods from the breaks between recordings, and
from then on talks in periods: "Period 2 at 3:55". **Untick anything that is not the game**, like a
warm-up or a recording started by accident (very short recordings are left out already). Then
click **Review the clips**.

If the folder has no `.LRV` files, a note on the video says so: the program makes its own previews
instead, so the first look at each clip takes a few seconds. **Got it** hides the note.

If you trust the tags and just want the videos, **Skip to export** goes straight to step 3.

---

## Step 2: review the clips and the look

Each tag is now a clip. The clips are along the bottom, grouped by period; the video plays the
current clip with the look applied.

![Step 2: reviewing the clips](docs/images/02-review.jpg)

**Watching the clips**

- **Play** (or `Space`) plays the clips one after another, like the finished highlights. Untick
  **Play all clips** to stop at the end of each.
- **Speed** plays at 1×, 2× or 4× (keys `1`, `2`, `4`).
- Click any clip at the bottom to jump to it. Its dot is **green** when its preview is ready and
  **yellow** while it is still being made (it plays a few seconds after you click it). On a
  laptop, swipe sideways with two fingers over the clips (or over the zoomed-in timeline) to
  scroll along them.
- The **timeline** under the video shows the clip in blue with its highlight marked, and a green
  graph of how much is happening near the net. Click or drag on it to move through the video, and
  scroll the mouse wheel over it to zoom in.
- The video is a small preview copy (**Preview · 432p** in its corner), so it looks softer than
  your videos will. Its colours and brightness match the real video, so the look you set here
  is the look you get, and the exported videos are made from the camera's full-size files.

**Making a clip longer or shorter.** Drag the white ends of the blue clip on the timeline. Or play
to where it should start and click **Start here** (`I`), or to where it should end and click **End
here** (`O`). **Reset** puts the usual length back.

**Moving a highlight.** Drag its marker along the timeline: the video follows, so you can see where
you are putting it. `Esc` before you let go puts it back. **Right-click** a marker to make it a
save, a goal or a plain highlight, or to delete it.

**Moving a clip.** If the clip starts too late or too early, you can also use the buttons:

| Button | Key | What it does |
| --- | --- | --- |
| **◀◀ 1 s** / **1 s ▶▶** | | Moves the clip by a second. |
| **◀ 0.2 s** / **0.2 s ▶** | `[` / `]` | Moves it a little. |
| **Move clip here** | `M` | Moves the clip so its highlight is the moment showing now. |
| **+ Add highlight here** | `A` | Adds a new clip at the moment showing now. |
| **Remove clip** | `Delete` | Removes a missed or accidental tag. |
| **Undo** | `Ctrl+Z` | Undoes the last change. |

Other keys: `←` / `→` jump 2 seconds (with `Shift`, 10), `,` / `.` step a frame, `↑` / `↓`
previous or next clip. The full list is under **Help > Keyboard shortcuts** (`F1`), and the
**Edit** menu has the same actions.

**Seconds before** and **Seconds after** (on the right) set how much of the game goes around every
tag whose clip you have not made longer or shorter. 7 and 3 suit most plays; make *before* longer
if your tags tend to be late.

**Saves and goals (optional).** Press `S` on a clip that was a save, or `G` on a goal (press again
to undo it). The clip shows it. If you mark every save, you can also turn on a running count of shots
and goals (see [step 3](#step-3-details-and-export)).

**Finding moments you forgot to tag.** Switch to **Whole game** at the top right. The timeline then
covers the whole game, with **P1**, **P2** and **P3** where each period starts, a marker for every
highlight, and a green graph that rises where play came near the net. Bright green with no blue clip
over it may be a play nobody tagged: **Next play** (or `↓`) jumps from one to the next. When you find one,
click **+ Add highlight here** (or press `A`, or `S` or `G` to add it as a save or a goal).

![Whole game: the whole game on the timeline, with each period, each highlight and play near the net](docs/images/04-whole-game.jpg)

Without the camera's `.LRV` files, the first look at a new part of the game takes a moment while
the program makes a preview of it. Playing through the whole game at 4× works best with them.

Your changes are saved as you go, in the game's folder, and are there when you open it again.

**Starting over.** **Go back to the camera's highlights** (on the right, under **Highlights**) undoes
every change to the clips and puts back the tags the camera recorded. Your edits are kept: **Bring
back my edits** returns them.


---

## Fixing a video that looks wrong

The program measures each recording and corrects the brightness and colour automatically (the
**Standard** starting point). Usually that is all it needs:

![The same moment straight from the camera, and with the Standard look](docs/images/03-before-after.jpg)

If something still looks off, use the sliders on the right. **Every change shows on the video
straight away, while it plays**, so play a clip and adjust until it looks right. Hold down
**Hold to see original** to compare with the camera's own picture, double-click a slider to put just
that one back, and **Reset** to put them all back.

| If the video... | Try |
| --- | --- |
| is too dark, or the ice looks grey | **Brightness** up |
| looks hazy or washed out | **Contrast** up |
| has dark jerseys that look like black blobs | **Contrast** down, or **Shadows** up |
| is from a dim rink and everything is murky | **Starting point: Dim rink**, then **Shadows** up |
| has a blue, yellow or green tint on the ice | **Auto white balance** up (100% removes the tint) |
| has dull colours, or colours that are too strong | **Colour** up or down |
| is tilted | **Straighten** (see below) |

**Straightening.** Tick **Grid** next to **Straighten** to keep guide lines on the video. Drag
the lines onto the crossbar, click a corner of the grid to pin it (a gold ring marks it), and
scroll to space the lines out from there to other marks on the ice. Then move **Straighten** until
the crossbar runs along a line. Use the crossbar near the middle of the picture: the camera's
wide lens bends the boards near the edges.

**One look for the whole game.** The look is the same for every recording, but each recording is
measured on its own, so a period filmed after the lights changed still ends up matching the
others. If one period really needs something different, tick **Give Period 2 its own look** (it
names the period showing) and adjust: only that period changes. A line under the box says where
your changes go. Untick it and the period goes back to the same look as the rest of the game.
The **Period** list at the top of the panel shows which period you are adjusting: pick another to
jump to it, and back again, to compare them.

Once the look is right, **Hide** folds the panel away to one line. The look still goes on the video.

**Brightness pumping.** If the brightness pulses up and down inside a clip, that is the camera's
automatic ISO. The preview shows it, but the exported video evens it out. (Locking ISO on the
camera prevents it; see [camera settings](#camera-settings).)

---

## Step 3: details and export

![Step 3: the game's details and the export](docs/images/05-export.jpg)

**The game (left).** Everything is optional. It is used for the file names, the YouTube title and
description, and the thumbnail prompt. It comes in two parts:

- **Your team and player**: your team, level and jersey colours, and the player the video is for
  (name, number, position). These are saved: type them once and every game after fills them in.
- **This game**: the opponent and their colours, home or away, the date, rink, tournament, score
  and any notes.

If a team is left blank, the program warns you, because the titles would say "Home" or "Away".

**Export (right).**

1. Choose **Highlights**, **Full game**, or both. For the full game, choose **One video of the
   whole game** or **A video for each period** (each with a fade and a "PERIOD 1" title, handy for
   a coach). Under each choice the program lists the files it will save and about how big they
   are, and the total against the free space on the drive.
2. If you marked the saves, **Show the shot count** adds a running count (SHOTS 11 GOALS 1) to the
   corner of the highlights and a shots line to the YouTube descriptions. It is off until you tick
   it, and counts only what you marked, so mark every save first.
3. Choose the quality:
   - **YouTube 1440p (recommended).** YouTube plays 1440p uploads at higher quality, even to
     people watching in 1080p.
   - **Smaller (1080p).** Quicker to make and upload. Good for a slow PC or a slow connection.
   - **Archive (full 4K).** The best copy to keep. Large files.
4. **Save to** shows where the videos will go: next to the game's videos, unless you **Choose...**
   another folder (remembered for the next game).
5. Click **How long will it take?** for an estimate, then **Export**.

On a recent laptop the highlights take a few minutes and the full game 10-30 minutes; without a
graphics card for video, much longer (the program suggests 1080p then). The computer will not go
to sleep while it exports. Plug a laptop in, and set Windows' **Power mode** to Balanced or Best
performance: in "Best power efficiency" an export can take three times as long. The program warns
you about both.

![Exporting](docs/images/06-exporting.jpg)

---

## Upload to YouTube

1. Go to [YouTube Studio](https://studio.youtube.com), click **Create** > **Upload videos**, and
   choose the video file. (**Open the folder** in the program shows where it is.)
2. In the program, click **Copy highlights title & description** (or **Copy full game title &
   description**). Paste it into YouTube's **Description** box. The first line is the title:
   cut it from there and paste it into the **Title** box.

   For the highlights it reads like this:

   ```text
   Lakeview Eagles vs Prairie Storm | Highlights | Nov 11, 2026

   Lakeview Eagles vs Prairie Storm - 23 highlights
   14U AA · Fall Classic
   Riverside Community Arena
   Wednesday, November 11, 2026
   Final: Lakeview Eagles 3, Prairie Storm 2
   Featuring #30 Alex (goalie)
   Shots on goal: 11 · Saves: 10 · Goals: 1 (.909)
   ```

   The shots line appears when **Show the shot count** is ticked.

   The full game's description also lists **chapters**: a time for each period and highlight.
   YouTube turns these into sections on the progress bar, so viewers can jump straight to a
   period or a highlight. You don't have to do anything for that.
3. **Thumbnail**: upload the one you made (see the next section). YouTube only allows custom
   thumbnails once your account is verified by phone, at
   [youtube.com/verify](https://www.youtube.com/verify).
4. **Audience**: YouTube asks whether the video is "made for kids". A game video meant for
   families and coaches usually is not, even though it shows kids playing; see YouTube's
   [guidance](https://support.google.com/youtube/answer/9528076) if unsure.
5. **Visibility**: we recommend **Unlisted**. Only people you give the link to can watch, and it
   does not show up in searches. Use **Public** only if everyone involved is happy with that.

YouTube shows the video in lower quality for a while after uploading. The 1440p version appears
once YouTube has finished processing it, which can take an hour or more for a full game.

---

## Make a thumbnail with ChatGPT or Gemini

1. On the Review step, find a good moment, pause on it, and click **Use this picture for the
   thumbnail...** (under the sliders). Scroll to **zoom in** on your player, drag to move, and leave
   some empty ice on one side for the words. **Save this picture** saves it with your look applied,
   next to the exported videos.

   ![A saved frame](docs/images/07-thumbnail-frame.jpg)
2. On the Export step, make sure your player's name and number are filled in. Under **Thumbnail**, type
   a **background colour** and an **accent colour** if you like, such as "dark navy" and "light blue"
   (they are kept for every game; left blank, your jersey colours are used). Then click **Copy
   thumbnail prompt**.
3. Open [ChatGPT](https://chatgpt.com) or [Gemini](https://gemini.google.com), **attach the saved
   frame** (the paperclip or **+** button), paste the prompt, and send it.
4. Check the picture it makes against your own: image tools sometimes misspell words, or change small
   things like jersey lettering, stripes and faces. If something is wrong, ask it to fix that ("the date should read Nov 11, 2026"). Then download the picture.
5. Upload it as the video's thumbnail in YouTube Studio. YouTube's limit is 2 MB: if the picture
   is bigger, open it in Paint and **Save as** JPEG.

The prompt asks for your real picture, tidied up, with your player's number and name in large text,
then their position, team, level, the opponent and the date. It tells the image tool not to add or
change anything on the ice. Without an attached picture, the tool invents a scene.

**Change the look...** lets you describe the style in your own words. The names, teams and date are
filled in for you either way.


---

## Troubleshooting

**"Windows protected your PC" when installing.** Click **More info**, then **Run anyway**. It
appears because the program is not signed with a paid certificate.

**The preview says "Making this clip's preview" or "Making a preview of this moment".** Without
the camera's `.LRV` files the program makes its own previews, a few seconds per clip; the message
counts the seconds and says how many are left. They are kept, so the next time you open the game
they are instant. Copy the `.LRV` files next time to skip this completely.

**The export is very slow.** Check that the laptop is plugged in to its own charger and that
Windows' **Power mode** (Settings > System > Power & battery) is Balanced or Best performance. The
Export step warns you when Windows is saving power, with a link to that setting.

**The video freezes or stays black.** Click **Reload video** (under the sliders).

**The export failed.** Try **Tools > Video encoder > Processor only**. It is slower, but does not depend
on your graphics card.

**It still fails, or something else went wrong.** Click **Copy diagnostics** at the bottom
right of the window and paste it into a [new issue](../../issues/new). It contains the program's
version, your PC's graphics card, the error and the program's recent log. The log names your
game folders, so read it through before posting (issues are public) and remove anything you'd
rather not share.

**Disk space.** The program keeps its previews in your user folder
(`%LocalAppData%\HockeyHighlightEditor`) and cleans out ones not used for two months; it
never keeps more than 20 GB. Uninstalling removes them.

---

The program uses [FFmpeg](https://ffmpeg.org) (included, licensed under the GNU GPL; its licence
and source details are in the `ffmpeg` folder where the program is installed). GoPro, HiLight and
Quik are trademarks of GoPro, Inc. Hockey Highlight Editor is not made by or connected with GoPro.

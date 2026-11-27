# Hockey Highlight Editor

For hockey parents: turn a game filmed on a GoPro into two videos ready for YouTube:

- **Highlights**: every moment you tagged during the game, cut together.
- **Full game**: the whole game in one file, with a chapter for each period and highlight.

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
| Resolution / frame rate | **4K, 60 fps** (2.7K or 1080p at 60 also work) | 60 fps keeps fast play smooth. 4K leaves room to straighten the picture without losing detail. |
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
that game, straight from the SD card (with a card reader, or the camera plugged in by USB):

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

The program lists each recording with its length and how many highlights were tagged in it.
**Untick anything that is not the game**, like a warm-up or a recording started by accident (very
short recordings are left out already). Then click **Review the clips**.

If you trust the tags and just want the videos, **Skip to export** goes straight to step 3.

---

## Step 2: review the clips and the look

Each tag is now a clip. The clips are along the bottom, grouped by period and by video file;
the video plays the current clip with the look applied.

![Step 2: reviewing the clips](docs/images/02-review.jpg)

**Watching the clips**

- **Play** plays the clips one after another, like the finished highlights. Untick **Play on
  into the next clip** to stop at the end of each.
- Click any clip at the bottom to jump to it. Its dot is **green** when its preview is ready and
  **yellow** while it is still being made (it plays a few seconds after you click it).

**Fixing a clip.** If the clip starts too late or too early, move its tag:

| Button | Key | What it does |
| --- | --- | --- |
| **◀◀ 1 s earlier** / **1 s later ▶▶** | | Moves the clip by a second. |
| **◀ 0.2 s** / **0.2 s ▶** | `[` / `]` | Moves it a little. |
| **Set highlight here** | `S` | Moves the tag to the moment showing now. |
| **+ Add highlight here** | `A` | Adds a new tag at the moment showing now. |
| **Remove clip** | `Delete` | Removes a missed or accidental tag. |
| **Undo** | `Ctrl+Z` | Undoes the last change. |

Other keys: `Space` play/pause, `←` / `→` jump 2 seconds, `↑` / `↓` previous or next clip.

**Seconds before** and **Seconds after** (on the right) set how much of the game goes around every
tag. 7 and 3 suit most plays; make *before* longer if your tags tend to be late.

**Finding moments you forgot to tag.** Switch to **Whole game** at the top right. The slider then
covers the whole game, with a tick for every tag. Drag to any moment, and when you find a play
you missed, click **+ Add highlight here**.

![Whole game: the slider covers the game, with a tick for each highlight](docs/images/04-whole-game.jpg)

Your changes are saved as you go, in the game's folder. **Restore the camera's highlights** puts
back the tags the camera recorded, if you want to start over.

---

## Fixing a video that looks wrong

The program measures each recording and corrects the brightness and colour automatically (the
**Standard** starting point). Usually that is all it needs:

![The same moment straight from the camera, and with the Standard look](docs/images/03-before-after.jpg)

If something still looks off, use the sliders on the right. **Every change shows on the video
straight away, while it plays**, so play a clip and adjust until it looks right. Hold down
**Hold to see original** to compare with the camera's own picture, and **Reset** to go back.

| If the video... | Try |
| --- | --- |
| is too dark, or the ice looks grey | **Brightness** up |
| looks hazy or washed out | **Contrast** up |
| has dark jerseys that look like black blobs | **Contrast** down, or **Shadows** up |
| is from a dim rink and everything is murky | **Starting point: Dim rink**, then **Shadows** up |
| has a blue, yellow or green tint on the ice | **Auto white balance** up (100% removes the tint) |
| has dull colours, or colours that are too strong | **Colour** up or down |
| is tilted | **Straighten**: line up the crossbar or the boards with the edge of the video |

**One look for the whole game.** The look is the same for every recording, but each recording is
measured on its own, so a period filmed after the lights changed still ends up matching the
others. If one recording really needs something different, tick **This recording only** while
watching it, then adjust.

**Brightness pumping.** If the brightness pulses up and down inside a clip, that is the camera's
automatic ISO. The preview shows it, but the exported video evens it out. (Locking ISO on the
camera prevents it; see [camera settings](#camera-settings).)

---

## Step 3: details and export

![Step 3: the game's details and the export](docs/images/05-export.jpg)

**The game (left).** Type in the teams, date, level, rink, score, jersey colours and, if the
video is for one player, their name, number and position. Everything is optional. It is used for
the file names, the YouTube title and description, and the thumbnail prompt. Your team, colours
and player are remembered for the next game.

**Export (right).**

1. Choose **Highlights**, **Full game**, or both. **Also save each period as its own file** adds
   a separate file per period, with a fade and a "PERIOD 1" title on each (handy for a coach).
2. Choose the quality:
   - **YouTube 1440p (recommended).** YouTube plays 1440p uploads at higher quality, even to
     people watching in 1080p.
   - **Smaller (1080p).** Quicker to make and upload. Good for a slow PC or a slow connection.
   - **Archive (full 4K).** The best copy to keep. Large files.
3. **Save to** is the folder for the videos; leave it empty to save them next to the game's
   videos.
4. Click **How long will it take?** for an estimate, then **Export**.

On a recent laptop the highlights take a few minutes and the full game 15-30 minutes; without a
graphics card for video, much longer (the program suggests 1080p then). The computer will not go
to sleep while it exports. Plug a laptop in: the program warns you if it is on battery.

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
   ```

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

1. On the Review step, find a good moment, pause on it, and click **Save this frame for the
   thumbnail** (under the sliders). The frame is saved as a full-size picture, with your look
   applied, next to the exported videos.

   ![A saved frame](docs/images/07-thumbnail-frame.jpg)
2. On the Export step, click **Copy thumbnail prompt**.
3. Open [ChatGPT](https://chatgpt.com) or [Gemini](https://gemini.google.com), **attach the saved
   frame** (the paperclip or **+** button), paste the prompt, and send it.
4. Check the text on the picture it makes: image tools sometimes misspell words. If something is
   wrong, ask it to fix that ("the date should read Nov 11, 2026"). Then download the picture.
5. Upload it as the video's thumbnail in YouTube Studio. YouTube's limit is 2 MB: if the picture
   is bigger, open it in Paint and **Save as** JPEG.

The prompt asks for a realistic picture based on your frame, with "HIGHLIGHTS" (or "FULL GAME"),
the teams, the date and the score in large text. The attached frame keeps the rink, the jerseys
and the camera angle true to your game. Without it, the image tool invents a scene.

---

## Troubleshooting

**"Windows protected your PC" when installing.** Click **More info**, then **Run anyway**. It
appears because the program is not signed with a paid certificate.

**The preview says "Getting this clip ready" or "Getting this moment ready".** Without the
camera's `.LRV` files the program makes its own previews, a few seconds per clip. They are kept,
so the next time you open the game they are instant. Copy the `.LRV` files next time to skip this
completely.

**The video freezes or stays black.** Click **Reload video** (under the sliders).

**The export failed, or something else went wrong.** Click **Copy diagnostics** at the bottom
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

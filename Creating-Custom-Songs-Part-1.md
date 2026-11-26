Band BoomBox includes a built-in Song Editor that allows you to create your own playable custom songs from audio files, or edit existing songs.

Creating a custom song is split into two parts:
1. The *Song Editor* (covered in this guide), where you set up the song's audio file, metadata, timing (BPM and offset), sections, and chart list.
2. The *Chart Editor*, where you place and edit the actual note sequences on the note highway for each difficulty. This is covered in [Creating Custom Songs Part 2](Creating-Custom-Songs-Part-2).

> **NOTE:** Please use a Keyboard and Mouse when navigating the Song Editor screens, as a keyboard is required for text input. Controllers are supported once you enter the Chart Editor to compose individual charts.

Before authoring your own charts, it is also recommended to read the [Official Charting Standard (OCS)](Official-Charting-Standard-(OCS)) for best practices and charting guidelines. For technical details on how songs are stored on disk, see the [SJSON File Format](SJSON-File-Format) page.

---

## Editor Main Menu

Selecting `Editor` from the game's Main Menu opens the Editor Main Menu:

![Editor Main Menu](Img/Editor/Editor-MainMenu.png)

From here, you can choose from the following options:

- **Create New Song**: Starts the step-by-step setup wizard for creating a new custom song from an audio file.
- **Edit Existing Song**: Opens a file browser where you can select an existing `.sjson` song file and jump directly to its Details screen.
- **Explore Main Songs Folder**: Opens your main custom Songs folder in your system's file explorer.
  - On Windows, this is typically located at `C:\Users\[Your Username]\Documents\My Games\Band BoomBox\Songs`.
  - On Linux, this is typically located at `~/My Games/Band BoomBox/Songs`.
- **Back To Main Menu**: Exits the editor and returns to the game's Main Menu.

---

## Step 1: Song Basics

When you select `Create New Song`, you are taken to the *Basics* screen to configure the files and folder for your new song:

![Song Basics](Img/Editor/Editor-SongBasics.png)

Fill in the three required fields:

1. **Audio File Path**: Click `Browse...` to select the audio file for your song. Supported formats are *.mp3*, *.ogg*, and *.flac*. When you proceed to the next step, this audio file will be automatically copied into your song's destination subfolder.
2. **Destination SJson Filename**: Enter a file name for the `.sjson` file that will store your song's metadata and charts (for example, *mysong.sjson*). If you leave off the `.sjson` extension, the editor will append it automatically. The file name itself has no impact on gameplay.
3. **Destination subfolder**: Enter a subfolder name where the `.sjson` file and copied audio file will be stored inside your main Songs folder (for example, *MyNewSong*).
   - The standard followed by the Official Song Collection is to use the song's audio artist as the subfolder name, and title as the SJSON filename, but you can organize your songs however you like. Placing multiple songs in the same subfolder, or organizing songs into nested sub-subfolders (such as *ArtistName/SongName*), are both supported.
   - Do not enter a full (absolute) path; a relative subfolder name is all that is needed.
   - The subfolder will be created automatically if it does not exist.


Click `Next` to create the subfolder, copy the audio file, generate a new song template (pre-populated with five empty difficulty charts), and advance to the *Details* screen.

---

## Step 2: Song Details and Timing

The Details screen is where you enter the song's metadata and synchronize its timing with the audio track:

![Song Details](Img/Editor/Editor-SongDetails.png)

### Names

- **Title** *(Required)*: The display title of the song.
- **Subtitle** *(Optional)*: Any secondary title information, such as a remix name or version.
- **Audio Artist** *(Required)*: The artist, band, or composer of the audio track.
- **Chart Author** *(Required)*: Your name or handle as the author of the chart.

### Timing

Getting the **BPM** and **Offset** accurate is essential for making sure notes line up with the music during gameplay. The editor provides built-in measurement and calibration tools for each timing setting:

- **BPM** *(Required)*: The tempo of the song in Beats Per Minute (between `1` and `999`).
  - If you know the song's BPM, you can enter it directly. Otherwise, click `Measure...` to open the interactive BPM measurement tool. While the audio plays, click the `Beat` button (or press `Enter`) along to every beat of the song. The tool displays rolling averages for the *Last Beat*, *Last 10 Beats*, and *Last 32 Beats*, as well as a rounded Estimated BPM. You can use the audio seek buttons (`|<<`, `<< 30`, `<< 3`, `>> 3`, `>> 30`) or `Reset` at any time. Keep tapping until Estimated BPM remains constant, then click `Done`.
  > **NOTE:** Only songs with constant BPM are supported. If a song has variable BPM, it will **not** work correctly in Band BoomBox.
- **Offset** *(Required)*: The time in seconds where the first playable beat of the song (Beat 0) begins. It is recommended to set this at least 3 seconds into the audio track. This field must be set as accurately as possible to ensure that notes are in sync with the music during gameplay.
- **Audio Start** *(Required)*: The time in seconds where audio playback begins when the song starts in-game.  Setting this a few seconds before *Offset* gives players time to get ready before the first note arrives.
  - When the `Auto` checkbox is checked (default), Audio Start is automatically calculated as 4 measures (16 beats) before Offset (or `0.0` if that would be negative). Uncheck `Auto` if you prefer to enter a custom value or set it manually with `Measure...`.
- **Length** *(Required)*: The time in seconds where the playable segment of the song ends.
- Clicking `Measure..` next to the Offset, Audio Start, or Length fields opens an interactive audio playback tool that allows you to seek through the track and set the value by clicking `Set` at the desired moment. The seek buttons (`|<<`, `<< 30`, `<< 3`, `>> 3`, `>> 30`) jump backward or forward in the track by the specified number of seconds.
- **Beats In Measure** *(Required)*: The number of beats in each measure (time signature numerator). Defaults to `4`, which implies a 4/4 time signature.

#### Fine Tuning Timing

Once you have initial values for *BPM* and *Offset*, click `Fine Tune Timing...` to test and calibrate them on an interactive note highway.

![Fine Tune Timing](Img/Editor/Editor-FineTuneTiming.png)

The Fine Tune screen generates a stream of test notes on every beat. Hit the notes along to the music using the `B` or `X` buttons on controller, or `A` and `D` keys on keyboard, while paying attention to whether your hits are early or late. Your hit accuracy in milliseconds is displayed for the *Last Hit*, *Last 10 Hits*, and *Last 32 Hits*, along with whether your hits are *Early*, *Late*, *Good*, or *Perfect!*.
- **Adjusting Offset**:
  - If your hits are consistently Early, decrease the Offset (`-0.1` or `-0.01`, or press `LB`).
  - If your hits are consistently Late, increase the Offset (`+0.01` or `+0.1`, or press `RB`).
  - You can also enable `Auto Adjust Offset` to have the editor automatically nudge the Offset based on your hit deviations as you play.
- **Adjusting BPM**:
  - If your hits start out *Perfect!* near the beginning of the song but gradually drift *Early* or *Late* as the song progresses, adjust the BPM (`-1`, `-0.1`, `+0.1`, `+1`).
- **Scroll Speed & Playback**:
  - Increase the note scroll Speed (`-100` / `+100`, or press `LT` / `RT`) to make visual timing easier to judge.
  - Use the Position buttons (`|<<`, `<< 30`, `<< 3`, `>> 3`, `>> 30`) to jump around the track and verify that beats stay aligned throughout the entire song.
  - Press *Turbo* (`Select` on controller, `Space` on keyboard) to restart the song, and reset the timing averages.
- Click `Done` (or press `Esc`) to return to the *Details* screen.

### Other

Scroll down the *Details* panel to access additional fields:

- **Version**: An integer version number for the song (defaults to `1`). If you distribute an updated version of your song later with significant chart changes, increment this number to reset players' local high scores for the song.
- **Issues** *(Optional)*: Leave blank if the song is complete and has no issues. Any text entered here is displayed as a notice on the Song Select and Difficulty Select screens.
- **Url** *(Optional)*: A website URL for the song or artist.

When all required fields are set, click `Next` to validate and save your *.sjson* file and continue to the *Song Charts* screen.

---

## Step 3: Song Charts and Sections

The *Song Charts* screen is divided into two side-by-side panels: *Charts* on the left and *Sections* on the right.

![Song Charts](Img/Editor/Editor-SongCharts.png)

### Managing Sections (Right Panel)

Before charting notes, it is good practice to divide your song into Sections (such as *Intro*, *Verse 1*, *Drop 1*, *Outro*). Section names are displayed on the HUD during gameplay, help you navigate your song inside the [Chart Editor](Creating-Custom-Songs-Part-2), and enable in-game *Section Bonuses* (for any section containing at least 8 notes).

Each section consists of a starting Beat number (where Beat `0` is the first playable beat at your song's *Offset*) and a unique *Section Name*:

1. **Setting the Beat**: Enter a beat number in the *Beat* field, or click one of the shortcut buttons (`+8`, `+16`, `+32`) to automatically add that many beats to the last section's beat (if no sections exist yet, clicking any of these sets the beat to `0`).
2. **Setting the Section Name**: Type a custom name into the *Section Name* field, or click one of the preset buttons.
   - Repeatable section presets are numbered automatically based on existing sections (for example, clicking *Drop* repeatedly will generate *Drop 1*, *Drop 2*, *Drop 3*), whereas *Intro* and *Outro* are not numbered.
3. **Adding or Splitting**:
   - Click `Add` to add the section to the list.
   - Click `Split` to divide a long preceding section into lettered subsections (for example, if `Verse 1` starts at beat `0` and you enter beat `32` and click `Split`, *Verse 1* is renamed to *Verse 1a* and the new section is named *Verse 1b*).
4. To delete an existing section, click its `Remove` button in the list.

For recommendations on best practices for sections, such as naming conventions, see the [Sections section of the Official Charting Standard](Official-Charting-Standard-(OCS)#sections).

### Managing Charts (Left Panel)

When creating a new song, some empty charts are created by default. You can customize which charts your song includes, but at least one non-empty chart is required for the song to be playable.

Each row in the Charts list has the following controls:

- **Group**: The group name for the chart (defaults to *Main*). Multiple charts of the same difficulty are allowed in a single song only if they have different group names.
- **Difficulty**: Dropdown menu to select the chart's difficulty mode (*Beginner*, *Medium*, *Mild*, *Hard*, etc.). See the [Difficulty Levels](Difficulty-Levels) page for details on each mode.
- **Difficulty Level**: The numerical difficulty rating shown in-game (must be at least `1`; typically ranges from `1` to `20`).
- **Average NPS**: Displays the chart's calculated average Notes Per Second in orange. This will display as `0.00` for newly created charts.
- **Edit**: Validates and saves the song, then opens that specific chart in the Chart Editor so you can compose or edit its notes.
- **Clone**: Creates a copy of the chart row. This is useful when you want to use an existing chart (such as *Hard*) as a starting template for another difficulty (such as *Expert* or *Mild*).
- **Remove**: Deletes the chart row from the song.

Below the chart list are two additional buttons:

- **Auto Difficulty**: Automatically calculates and assigns recommended Difficulty Level numbers to all charts in the list based on their difficulty mode and Average NPS (see [Recommended Difficulty Ratings in the OCS](Official-Charting-Standard-(OCS)#recommended-difficulty-ratings)).
- **Add**: Adds a new blank chart to the list.

---

## Step 4: Editing Individual Charts and Saving

To author the note sequences for a chart, click `Edit` next to that chart in the Song Charts screen. See the [Creating Custom Songs Part 2](Creating-Custom-Songs-Part-2) page for complete instructions on how to do this. Once you finish editing a chart in the Chart Editor and return to the Song Charts screen:

1. Remove any unused/empty default charts that you do not plan to include (or finish charting them).
2. Click `Auto Difficulty` (or manually adjust the Difficulty Level values) now that your charts have notes and calculated NPS values.
3. Click `Save and Complete` in the bottom-right corner to validate your charts, save all changes to the `.sjson` file, and return to the Editor Main Menu. Your custom song is now ready to play!

## Introduction

The Band BoomBox Official Charting Standard is a set of guidelines that provides recommendations and best practices on how song charts (note sequences) should be authored. All "official" songs - namely those included with the game itself - use this standard. The standard has been refined during development of Band BoomBox itself, making it very useful to anyone starting out authoring their own custom songs (referred to as "Customs" in the rest of this page), or to those wanting to author customs with a similar style to the official ones.

Note that the OCS is a set of guidelines, not rules. That means you are welcome to ignore any part of it - or all of it - when charting your own custom songs. That said, if you are publishing or sharing multiple customs, and they don't follow the OCS, please consider documenting your preferred charting standard, so that your fellow players and chart authors know what to expect.

## Common Terms

### Note Types

 * Every note in a Band BoomBox chart is assigned a *type* and a *class*. A note's type determines which button is used to hit it. The following note types are available:

<table>
<tr>
    <td><img src="Img/Notes/NoteIcon-A.png" height="75"/> </td>
    <td><img src="Img/Notes/NoteIcon-B.png" height="75"/> </td>
    <td><img src="Img/Notes/NoteIcon-X.png" height="75"/> </td>
    <td><img src="Img/Notes/NoteIcon-Y.png" height="75"/> </td>
    <td><img src="Img/Notes/NoteIcon-AnyB.png" height="75"/> </td>
</tr>
<tr>
    <td>A</td>
    <td>B</td>
    <td>X</td>
    <td>Y</td>
    <td>AnyB</td>
</tr>
<tr>
    <td><img src="Img/Notes/NoteIcon-Down.png" height="75"/> </td>
    <td><img src="Img/Notes/NoteIcon-Right.png" height="75"/> </td>
    <td><img src="Img/Notes/NoteIcon-Left.png" height="75"/> </td>
    <td><img src="Img/Notes/NoteIcon-Up.png" height="75"/> </td>
    <td><img src="Img/Notes/NoteIcon-AnyD.png" height="75"/> </td>
</tr>
<tr>
    <td>Down</td>
    <td>Right</td>
    <td>Left</td>
    <td>Up</td>
    <td>AnyD</td>
</tr>
<tr>
    <td><img src="Img/Notes/NoteIcon-LB.png" height="75"/> </td>
    <td><img src="Img/Notes/NoteIcon-RB.png" height="75"/> </td>
    <td><img src="Img/Notes/NoteIcon-AnyT.png" height="75"/> </td>
</tr>
<tr>
    <td>LB</td>
    <td>RB</td>
    <td>AnyT</td>
</tr>
</table>

 * Note that the *AnyT* note type is not typically used in any chart difficulty, but it is nonetheless present in the game.
 * In addition to a *note type*, each note is also assigned a *note class*. A note's class determines what action (if any) the player should take to hit it. The following note classes are available:
   * Tap - This note is hit by pressing the appropriate button once
   * Hold - This note is hit by holding down the appropriate button, until its corresponding Release note arrives. **Note: every Hold note must be followed by a Release note!**
   * Release - This note marks the end of a Hold note. It is hit by releasing the appropriate button.

### Allowed Notes

The term *Allowed Notes* refers to which note types are recommended for each difficulty in a chart. Each difficulty (Beginner, Medium, Hard, Expert, Extra) has its own set of allowed note types, which are detailed in the following sections. It is strongly recommended to use only these note types when authoring custom songs, as they have been specifically chosen to provide a smooth difficulty curve that can accommodate a wide range of player skill levels.

By default, the built-in Chart Editor will prevent authors from adding note types into chart difficulties that fall outside of the allowed notes list for the current difficulty. However, this behaviour can be disabled by setting the "Allow All Note Types" option to "On" in the Editor Options menu. 

Although the OCS defines which notes are valid for each difficulty in Band BoomBox, any note type can nonetheless be used in any difficulty. Although using note types outside the allowed note list for the chart's difficulty is not recommended, doing so will not cause issues during gameplay.

### Transfers
A *Transfer* is defined as any part of a chart where one Hold note begins at the same time as another one ends, like this:

![BandBoomBox_Transfers](Img/OCS/OCS-Transfer.png)

Hitting a Transfer accurately is tricky, especially for less experienced players. For that reason, they should be used sparingly on lower difficulties (see the difficulty sections below for details).

Note that a Tap note at the end of a Hold note is *not* considered a Transfer. It can still be tricky for less experienced players to hit patterns like these, but they are generally slightly easier than Transfers.

![BandBoomBox_NoTransfer](Img/OCS/OCS-NoTransfer.png)

### One Hand Tapping
*One Hand Tapping* refers to a note sequence that involves multiple consecutive notes on the same lane, which should generally be avoided. See the [One Hand Tapping page](One-Hand-Tapping) for details.

### One Button Tapping
*One Button Tapping* refers to a note sequence that involves hitting the exact same input multiple times. See the [One Hand Tapping page](One-Hand-Tapping) for details.


## Sections
Any chart that follows the OCS must include proper sections. These are used to partition the song into distinct regions, the boundaries of which are shown on the note highway like this:

![Image](Img/OCS/OCS-SectionBoundary.png)

Prior to v1.5.3, sections did not have any significant impact on gameplay, other than displaying the current section name in the bottom left corner of the screen during gameplay, but they were still useful during the charting process. However, newer versions of Band BoomBox (v1.5.3 and later) introduced *section bonuses*, which require properly defined sections in the chart to function properly.

Chart sections can be added or changed on the Song Charts screen in the Editor:

![Song Charts Screen](Img/OCS/OCS-SongChartsScreen.png)

Each section consists of a beat number, and a name. The beat number indicates where in the song chart the section begins, with the first *playable* beat being beat 0. Each section must have a unique name. While sections can be named however you like, officially charted songs generally use the following keywords:

* Intro
* Outro
* Verse
* Chorus
* Prechorus
* Drop
* Bridge
* Break

In addition, the following guidelines are recommended:
* The definitions of the above names aren't set in stone, so feel free to use them as you see fit when designating sections in your chart. Outside of Band BoomBox, terms such as *Verse*, *Chorus*, typically refer to songs that have lyrics, but these can be used in Band BoomBox charts regardless of whether they have lyrics or not.
* The same keyword can be used multiple times. In such cases, add a sequence number to the end of the name to keep them unique. For example: *"Verse 1", "Verse 2", "Verse 3"*.
* Even if a section keyword is only used once, it should *still* end in a number. For example: *"Bridge 1"*, instead of just *"Bridge"*. *Intro* and *Outro* are exceptions to this rule.
* Sections can be of any length, but having a new section every 32 beats is generally a good guideline for songs of average BPM.
  * If a song's section continues for much longer than the above guideline (for example, a Verse with 64 beats), consider splitting it into two or more sub-sections. Subsections are indicated with a letter at the end of the section's name. For example:  *"Verse 1a", "Verse 1b", "Verse 1c"*
  * Shorter sections are perfectly fine, especially for small *Break* sections.
 
> **NOTE:** A section that doesn't contain at least 8 notes is **not** eligible for a Section Bonus. These will be shown as *N/A* in the Results screen.

## Recommended Difficulty Ratings

The following table lists the recommended difficulty ratings for charts. This rating is primarily based on the chart's difficulty (Medium, Mild, Hard etc), and its average NPS (Notes Per Second), as displayed in-game and in the Chart Editor. For Extra charts, use whichever difficulty has the same number of buttons that the chart uses.

Difficulty | Rating | Min NPS | Max NPS
-- | -- | -- | --
Beginner | 1 | 0.01 | 1.20
  | 2 | 1.20 | 1.80
  | 3 | 1.81 | 2.50
  |   |   |  
Medium | 2 | 1.00 | 1.30
  | 3 | 1.30 | 1.55
  | 4 | 1.56 | 1.90
  | 5 | 1.91 | 2.30
  | 6 | 2.31 | 3.00
  |   |   |  
Mild | 4 | 1.30 | 1.80
  | 5 | 1.81 | 2.30
  | 6 | 2.31 | 2.60
  | 7 | 2.61 | 3.00
  | 8 | 3.01 | 3.50
  |   |   |  
Hard | 6 | 1.60 | 2.00
  | 7 | 2.00 | 2.60
  | 8 | 2.60 | 2.90
  | 9 | 2.91 | 3.30
  | 10 | 3.31 | 3.70
  | 11 | 3.70 | 4.50
  | 12 | 4.51 | 5.10
  | 13 | 5.11 | 5.70
  |   |   |  
Expert | 10 | 2.01 | 2.50
  | 11 | 2.51 | 3.10
  | 12 | 3.11 | 3.70
  | 13 | 3.71 | 4.20
  | 14 | 4.21 | 5.00
  | 15 | 5.01 | 5.50
  | 16 | 5.51 | 6.20
  | 17 | 6.21 | 6.90

## General Guidelines

* When charting a song, always try to follow the song's melody and rhythm as closely as possible. The chart should feel like a natural extension of the song, rather than something that was arbitrarily added on top of it.
* One of the main factors that determines a chart's difficulty is its note density, measured in average Notes Per Second (NPS). When charting a song, try to avoid having sections with a sudden spike in average NPS. This includes having charts where the end of the song is significantly more difficult than the rest of the song. Instead, try to have a consistent difficulty throughout the song where it makes sense.
  * On the other hand, having sections with a sudden drop in average NPS is acceptable, as it is fairly common for songs to have less intense sections, such as a bridge or a breakdown. However, avoid having sections that are completely empty, unless the song itself has a long pause in the music.

## Guidelines per Difficulty

### Beginner

* Beginner difficulty uses only two note types: AnyD (Any Direction, on the middle lane) and AnyB (Any Button, on the bottom lane). Do not use any other note types on this difficulty. Likewise, avoid using the AnyD and AnyB note types on any difficulty other than Beginner.

![NoteExamples_Beginner](Img/Notes/NoteExamples_Beginner.png)

* Avoid Transfers, even if they would accurately follow the song's melody. Instead, consider shortening the affected Hold notes, or converting them to Tap notes.
* Avoid having to hit two notes at the same time.
* When creating Beginner charts, remember that they should be very easy. Beginner charts are intended for players with no prior experience with rhythm games. If in doubt, rather make a Beginner chart too easy instead of too difficult.
* Note density: Beginner charts should typically have one note per two beats on songs with an average BPM, with the occasional small chain of notes on every beat. Avoid placing notes that are not on beat, unless absolutely necessary.

### Medium

* Medium difficulty uses four note types: Left, Down, A and B. Do not use any other note types on this difficulty. 
![NoteExamples_Medium](Img/Notes/NoteExamples_Medium.png)

* Transfers are allowed, but they should be used sparingly, with plenty of gap on either side to allow players to focus on hitting them.
* Even though four note types are available, avoid using all four note types in a row. For example, the sequence below should be simplified like this:
![BandBoomBox_MediumComplex](Img/OCS/OCS-MediumComplex.png)<br/> 
Original (avoid)
![BandBoomBox_MediumSimplified](Img/OCS/OCS-MediumSimplified.png) <br/>
Simplified (recommended)

* Two notes at the same time are acceptable, as long as they avoid excessive One Hand Tapping. When having multiple double notes in a row, these should consist of simple, easy to hit sequences.

* Note density: Medium charts should typically have one note per beat on songs with an average BPM, with the occasional break. A good rule of thumb is to have one break after a chain of seven notes.

### Mild

* Mild difficulty uses six note types: Left, Down, Right,  A, B, and X. Do not use any other note types on this difficulty. 
![NoteExamples_Mild](Img/Notes/NoteExamples_Mild.png)

* Transfers are allowed, with less gap needed on either side of them.
* Unlike with *Medium* charts, try to use all six button types regularly.
* Two notes at the same time are acceptable, as long as they avoid excessive One Hand Tapping. When having multiple double notes in a row, these should consist of simple, easy to hit sequences.

* Note density: Mild charts should mostly have one note per beat on songs with an average BPM. They should have 1/2 beat note patterns as well, but these should be rare, and consist of easy to hit patterns, like this:
![MildHalfBeats](Img/OCS/OCS-MildHalfBeats.png)

* A sequence of 1/2 beat notes should have at most three notes, and should not use more than two different buttons. If a sequence has more than three notes, simplify it by removing some. Which notes should be removed will vary depending on what "feels" better to play.

![MildSequenceBad](Img/OCS/OCS-MildSequenceBad.png)  <br/>
(Avoid)

![MildSequenceGood](Img/OCS/OCS-MildSequenceSimplified.png) <br/>
(Good)

### Hard
* Hard difficulty uses eight note types: Left, Down, Up, Right, A, B, X and Y. Do not place any notes on the top lane on this difficulty.
![NoteExamples_Hard](Img/Notes/NoteExamples_Hard.png)

* Transfers are allowed, as are more complicated patterns directly before or after them. 
* Two notes at the same time are acceptable, as long as they avoid excessive One Hand Tapping. When having multiple double notes in a row, these can use more complicated sequences than Medium or Mild charts.
* Note density: Hard charts should typically have small chains of 1/2 beat notes on songs with an average BPM. A good rule of thumb is to only have chains of at most 7 notes. Split chains longer than this into two by adding a gap. Occasional 1/3 beat notes are allowed as well if they follow the song's rhythm, but these should be used rarely.
  * Each chain of 1/2 beat notes should only use at most four different buttons. If a chain has more than four buttons, simplify it by using the same button multiple times. For example:

  ![HardChainComplex](Img/OCS/OCS-HardChainComplex.png) <br/>
  (Avoid)

  ![HardChainSimplified](Img/OCS/OCS-HardChainSimplified.png) <br/>
  (Good)

  * In addition to the above guideline, avoid cycling between all four buttons rapidly in a chain. For example:

  ![HardChainBad](Img/OCS/OCS-HardChain4Colour.png) <br/>
  (Avoid)

  ![HardChainGoodColour1](Img/OCS/OCS-HardChainGoodColour1.png) <br/>
  (Good)

  ![HardChainGoodColour2](Img/OCS/OCS-HardChainGoodColour2.png) <br/>
  (Good)

### Expert
* Expert difficulty uses ten note types: Left, Down, Up, Right, A, B, X, Y, LB and RB. Expert charts should use all three lanes.
![NoteExamples_Expert](Img/Notes/NoteExamples_Expert.png)

* All three lanes should have roughly equal number of notes. Avoid cases where one lane is rarely used (usually the top lane, when converting from Hard charts).
* Since Expert charts use all three lanes, the guidelines for avoiding One Hand Tapping are slightly different compared to other difficulties that use two lanes. See the [One Hand Tapping page](One-Hand-Tapping) for details.
* Although all three lanes are in use, three notes at the same time are not allowed. 

![BandBoomBox_ExpertTripleNotes](Img/OCS/OCS-ExpertTripleNotes.png)

* This rule also applies to Hold Releases, as well as Transfers. Avoid having two notes plus a Release note at the same time (or similar).

![BandBoomBox_ThreeLaneA](Img/OCS/OCS-ExpertBadTransfer.png)

* All three lanes can be used at the same time, as long as the notes are staggered. For example, these patterns are acceptable:

![BandBoomBox_ThreeLaneA](Img/OCS/OCS-ThreeLaneA.png)
![BandBoomBox_ThreeLaneB](Img/OCS/OCS-ThreeLaneB.png)

* Three Release notes at the same time are also allowed, provided that the Hold notes don't *start* at the same time.

### Extra
* The Extra difficulty, as the name implies, is extra space for chart authors to do anything they like. There is only one rule for Extra charts:
  * *Anything goes*. 
* There are no restrictions on the patterns or note types that can be used in an Extra chart.
* Possible uses for the Extra difficulty include:
  * Charts that have a difficulty in between two other difficulties (for example, between Mild and Hard)
  * Charts that are even more difficult than the Expert chart
  * Experimental charts that brazenly defy the OCS or any common sense



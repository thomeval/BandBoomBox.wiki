## v1.2.4
- The main focus of this update is upgrading the version of the Unity engine that Band BoomBox runs on, from 2021.2 to 2022.3 LTS. There should be no noticeable changes to gameplay.
- Fixed crash when selecting a song that doesn't have a "Main" chart group.
- Profiles list in the Player Join screen is now sorted by when they last played, with the most recent players being shown first.
- Added secret code to enable Extra difficulty in-game if it has been disabled somehow. To enable it, press Down, Down, Down on the title screen *before* pressing Start or Enter.
- Player Join screen: Added a shortcut to select the [Guest] option in the profiles list: Yellow button (Y)
- Evaluation screen now shows Chart Group as well as difficulty (if the player's Chart Group isn't "Main")
- Fixed "Ready" state not being displayed in Evaluation frames when wide frames are used (1-2 players)
- Fixed Turbo note highway background animation not scrolling correctly in 4 player games.
- Player Join Screen: Renamed "Momentum" to "Momentum Speed" to be more clear.
- Gameplay screen: Player name labels on the note highways are now much larger and harder to miss.


## v1.2.3
- This update introduces a new option to Song Selection in Network play: Turns. With this option, players will take turns choosing the next song, and not be allowed to select a song unless its their turn.
- Added a check to prevent players from selecting a song that the server doesn't have in Network play. This will be expanded later to check that *all* players in the current session have the selected song.
- Fixed player duplication bug when P2 leaves and rejoins in a network game.
- Fixed EXP bonus for a large number of players.

## v1.2.2
- This update includes numerous fixes and improvements for Network play, including:
  - Renamed "Play Online" to "Network Play" in the main menu to better indicate its intended use.
  - Completely revamped Network Play menu to be controller friendly as much as possible.
  - Join IP, Join and Host Port, Max players and song selection rules are now saved to settings and remembered for subsequent network games.
  - Added sound effects when a player joins or leaves a network game.
  - Fixed stars not being calculated correctly in network games. Also fixed currently earned stars not being synced during a network game.
- Fixed N.E.R.F. difficulty not displaying correctly on Evaluation screen.
- Fixed EXP % bonuses not be formatted correctly on Evaluation screen.
- ACE: Release notes can now be moved by placing another Release note before or after it on the same lane.
- Fixed the game not starting up if settings.json file is corrupt.

## v1.2.0
- Introducing LAN multiplayer! This allows multiple machines on the same local network to play together. 
  - Games with more than 4 players are supported! The default maximum is 8, but this can be increased up to 32 if desired.
  - Up to two players can participate on each machine (6 players on 3 machines, etc).
  - Although online play is theoretically possible, this is not officially supported and has not been tested. 
  - Note that this feature is **highly experimental**. Feel free to have fun, but expect plenty of bugs, unfinished features and other strange behaviour. Bug reports and contributions to fix network multiplayer bugs are welcome.
- Added confirmation message when selecting a N.E.R.F. difficulty chart for the first time.
- Added new menu sound effects for player 2, and unique "selection confirmed" sound effects for each local player.
- Slightly reduced the requirements for 7 stars when playing with 2 or more players.
- Evaluation screen now displays the ranking (1st, 2nd, etc) for each player.


## v1.1.0

- Introducing N.E.R.F. (Not Even Remotely Fair) difficulty! This insane difficulty level features twelve button gameplay (including RT and LT notes for the first time) along with even denser note charts - perfect for those that find Expert difficulty too easy. For your own safety, this difficulty is locked by default and must be unlocked, either by entering a secret code on the title screen, or by manually editing your settings file.
  - This update also features a new N.E.R.F. difficulty chart for one of the included songs: "Medium Stakes Battle"
- Added "Restart" and "Change Difficulty" options to the in-game pause menu.
- Fixed note highway hit animation not triggering on the middle lane, and updated this animation to require a COOL hit or better.
- Fixed grade sprites being visible out of bounds in the Difficulty Select screen.
- Tweaked menu highlight sprite to be more visible.

## v1.0.3
- Added additional sound effects for obtaining 6 or 7 stars
- Added a second playable song: "Future Greatness"

## v1.0.2
- Added an unlock system for a new feature that will be announced in the v1.1.0 release.
- New graphics for grade symbols
- Editor: Added shortcuts to all song folders in folder browser.

## v1.0.1
- ACE: Fixed selected region highlight sometimes not moving
- Fixed chart group not updating correctly in Difficulty Select Screen

## v1.0.0
- Initial Release
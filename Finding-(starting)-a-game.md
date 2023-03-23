There are two main ways of getting a random match. **Automatch (Quick Match Finder)** will try to automatically find a game with similar preferences to yours. **Custom Match** allows you to specify exactly what settings you want and then show the challenge publicly for anyone to handpick.

:exclamation: Once any game has started you have a short window to cancel the game should you notice something is not to your liking (by clicking "cancel"). However once six moves have been made the "cancel" button changes to "resign" and stopping the match now will count as a loss towards your rating.

# Automatch (Quick Match Finder)
Automatch is the simplest way of finding a game. Just select your board size (you can have multiple selected if you do not mind either) and click a button with your preferred game speed and then wait or chat, while the computer is looking for a match to suit you. If a match is found you will hear "game started" to let you know (unless you have changed or disabled the alert in your settings).

The three available game speeds are:
* **Blitz** (very fast game with about 10s per move)
* **Normal** (leisure paced game, but still done in one sitting - about 30s per move)
* **Correspondence** (Game played over several days, where players are not present most of the time. About 1 day per move) _- You can press the correspondence button several times to create several challenges_

![Automatch](http://adamruzicka.cz/OGS/automatch.gif)

Notice the scatter plot on the right which shows available challenges. The horizontal line shows the user's rank, and each of the points is an available game (not necessarily eligible according to each user settings)

![Scatterplot](https://i.imgur.com/nQhzQnw.png)

and the meaning of the colors is as follows:
* **blue** for live games.
* **green** ranked 19x19 games one can accept.
* **magenta** ranked 13x13 games one can accept.
* **cyan** ranked 9x9 games one can accept.
* **orange** unranked games one can accept (any board size).
* **red** own challenges.
* **gray** not acceptable challenges.


### Adjusting the Automatch
You can adjust the automatch settings by clicking the cog button in the upper right of the Automatch window

![Automatch settings](http://adamruzicka.cz/OGS/adjustautomatch.jpg)

The settings are unique for each game speed. 
* **Opponent rank range** (limit the rank of opponents that will be able to play with you) "-" being how many ranks weaker your opponent can be and "+" being how many ranks stronger.
* **Handicap** (you can select to prefer or require playing with or without a handicap)
* **Time Control** (prefer or require certain time control)
* **Rules** (prefer or require selected rules - like Japanese or Chinese)

# Custom Game
This option allows you to create a game precisely as you want and display it publically for anyone with an eligible rank to accept. 

To accept a custom challenge from another player just look through the list below the automatch box (sorted by live first, correspondence second) and click "accept" to see the full details.  Check the details and then click "accept" or "close".
If a challenge that would fully suit you is not avilable, **create your own** by clicking the "Create" button. A window with preferences will pop up.

![Custom settings](http://adamruzicka.cz/OGS/custom.jpg)

* **Game name** (this will be visible in your game records for easy identification of different games)
* **Private** (when enabled only your opponent and our moderators will be able to observe the game. Even after the game is over it will remain inaccessible for others, unless you specifically invite them by the access settings from the dock panel)
* **Ranked** (when disabled the game will not count towards player's rating - just for fun.) Note: Ranked games can't be private.
* **Board Size** (select one of the "common" board sizes or define your own by selecting custom)
* **Rules** (select what rule sets you want to play under. Most common is Japanese. For differences check here: https://online-go.com/docs/go-rules-comparison-matrix and https://senseis.xmp.net/?RulesOfGo)
* **Game Speed** (switch between Blitz, Live, or Correspondence speed.)
* **Time Control** (for differences between game clocks check [here](#basic-time-controls-explained))
* **Pause on weekends** _only available for correspondence games_ (the clock will be paused during weekends)
* **[Handicap](https://github.com/online-go/online-go.com/wiki/Automatic-handicap-calculations)** (enable automatic or adjust the number of handicap stones)
* **Komi** (komi is the compensation for white having the second move. You can set custom amount - _only in unranked games_)
* **Your Color** (random will pick on random, Automatic assigns white to the stronger player or chose black or white directly)
* **Disable Analysis** (when checked you and your opponent will be unable to test variations with Analysis mode until the game is over. This also disables conditional moves in correspondence games)
* **Restrict Rank** (when checked you can choose the range of ranks that may accept your game.  "Minimum Ranking" refers to the weakest allowed rank and "Maximum Ranking", the strongest.)  Note: If you don't restrict rank, a limit of +-9 still applies for ranked games.

Click "Create Challenge" when all is set and wait for your game. The following intermediate screen will appear and after that, if your challenge is accepted, a go board will be shown.

<img width="744" alt="Scherm­afbeelding 2023-03-07 om 18 33 45" src="https://user-images.githubusercontent.com/69151168/223503785-ac13ca3a-14ae-4f2d-ae8b-21c73bdf9391.png">

# Accepting a challenge

You can also accept challenges set by others. If you click `Accept` (see the diagram below), a game will start.

<img width="1019" alt="Scherm­afbeelding 2023-03-23 om 11 59 37" src="https://user-images.githubusercontent.com/69151168/227184445-72ec8d08-842f-4f8c-ad2e-cc7298008668.png">


By (un)clicking the boxes in the top rectangular, you can customise the challenges that you want to have shown to you.

Sometimes challenges come with a warning.

<img width="764" alt="Scherm­afbeelding 2023-03-23 om 12 10 01" src="https://user-images.githubusercontent.com/69151168/227185958-333b8c7e-6613-449b-a570-8cc2d284e477.png">

If you hover over the `orange triangle`, the warning is shown to you.

<img width="741" alt="Scherm­afbeelding 2023-03-23 om 12 09 48" src="https://user-images.githubusercontent.com/69151168/227185950-a599aa2c-7646-45b7-a90f-96af1ee8bbc3.png">

The warnings can be:
- unusual time setting
- handicap=*
- unusual komi

If you set a challenge yourself your game will appear at the bottom of the list with a red `Remove` button in front of it. So if you change your mind in time, you can withdraw your challenge.

<img width="1006" alt="Scherm­afbeelding 2023-03-23 om 12 18 37" src="https://user-images.githubusercontent.com/69151168/227188019-b44385b1-39e8-49b1-9ca3-3a0d608c0194.png">

# Challenging a Player (a Friend) Directly
To issue a direct challenge you have to find the player first. Clicking the upper left OGS logo on any page brings up a menu. There is a search bar right below. Type until the player you are looking for is displayed. Click on his/her name and select challenge. This works anywhere on the site where you can see a player's name (in chat for example).

The challenge box will pop up. Set up your preferences and click "Send Challenge"

![Direct challenge](http://adamruzicka.cz/OGS/direct.gif)

# Play with a Bot (AI)
:grey_exclamation: Bots are not run by OGS but by our players. You can find the administrator of a bot and details about it in the bot's profile.

To challenge a robot rather than a human, click Computer on the Play page. A challenge window similar to custom games will appear. Select the preferred robot (their approximate ranks are displayed) and your preferences.
Undoing a move via an undo button usually is not possible (because there is no such button in games against bots), but sometimes there are exceptions, where you can type 'undo' in the game chat and the move will be undone. When this is the case, the bot will state this possibility in the game chat.

![Bot](http://adamruzicka.cz/OGS/Challengeabot.jpg)

:exclamation: Certain bots only accept a limited variety of settings. If your game is getting rejected try looking into the bots profile by searching its name to see what sort of challenges the bot accepts.

:exclamation: Bots (artificial intelligence) are not allowed to participate in tournaments (with the exception of _bot only_ tournaments).

# Basic Time Controls Explained
For more detailed explanation see here: https://senseis.xmp.net/?TimeSystems
* Fischer (Most popular for correspondence games. There is some initial time on the clock which ticks down naturally, but gets increased by a set increment after each move. You can adjust the maximum time it can be brought up to)
* Simple (you have a set time for each move.)
* Byo-Yomi (Most popular for live games. There is some initial time on the clock which ticks down naturally. Once the main time is depleted you have a set time period for each move. If you make a move within this period it resets. If you fail to make a move you lose a "life" by depleting all "lives" you lose by timeout)
* Canadian (you have a set period to place X stones. If you play X stones within the period allowed it resets)
* Absolute (you have a set time to complete the game and no way of getting more. While this is a good setting for certain situations, beware, as it can be exploited)

On the 'Play' page the abbreviated display of time settings looks something like this:  
Fischer: 3m+ 20s up to 5m  
Simple: 1m/move  
Byo-yomi: 20m+5x 30s  
Canadian: 10m+ 3m/10  
Absolute: 15m  

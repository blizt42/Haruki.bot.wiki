# THE CODE ON THIS REPOSITORY HAS BEEN DISCONTINUED PUBLICLY, this means that version is Up to 1.5
-----------------------------
# Haruki.bot

Music bot revamped

Any sensitive data are removed.

Bot created by bamb00#4632

Note
----------------------------
* The 3rd major version of the discord bot Haruki
* If you somehow managed to stumble across this page, hi I guess
* 'music' folder needs to be added for it to work
* some commands may not work as they contain sensitive data (Yes, which have been removed)
* Codes are tweaked to suit the bot Haruki

> OWO what's this? - Haruki

Add bot to server
----------------------------
DISCONTINUED 

Python modules
---------------------------
  * ffmpeg
  * dnspython
  * googlesearch
  * praw
  * discord.py 1.5.1
  * [libsodium-dev](https://pynacl.readthedocs.io/eb/stable/install/) sudo apt-install libsodium-dev
  * pynacl
  * azurlane
  * prsaw
  * randomstuff
  * nekos

# Patch Notes for Haruki bot.

@ 5/8/2021 HarukiV1.2
--------------------------------------
* Added check_url method under YTDLSource class
* Removed inside global variable
* Modified change_status()
* Modified help command
* Reworked `dma` command to only allow 3 msg max
* Reworked `view` command to show now playing and searched song based on input
* Reworked music player part of play command to allow pausing of song
* Added `pause` command
* modified `shutdown` command (untested)

> OWO whats this? ~Haruki

@ 5/9/2021 HarukiV1.3
--------------------------------------
* Modified check_url in Class YTDLSource to only extract data from search
* Modified `view` command to only allow up to first 5 songs to be searched to prevent overloading
* Added global variable loopsong
* Modified `play` command to use allow looping
* Added new `loop` command

### Minor changes
* Global nowplaying set to say No song playing when initialized
* Added `help loop` to `help` command

> Time to listen to the same music again! ~Haruki

@ 5/11/2021 HarukiV1.4 (Organization Update)
--------------------------------------
* Complete rework of the Haruki's frame work (one main script into multiple scripts)
* Removed global variables
* Usage of OOP instead of full modular programming
* Usage of cogs to separate command category
* Commands have been separated into individual file in the new cogs folder
* Music has been reworked yet again (3rd version) (Using asyncio)
* Added cogs folder
* Added misc folder
* Added Admin command cog

### Music rework
* MusicPlayer class is added (allows multiple server to listen at once)
* Playing a playlist is now done using asyncio task, event and loop function
* Added `resume` command
* Removed `queue` command

### Minor changes
* Haruki.jpg moved to misc folder
* Added yeetball.txt to misc folder
* Modified `yeetball` command to access responses from yeetball.txt

> WoAh TEcHnOLogy ~Haruki

@ 5/16/2021 HarukiV1.5
--------------------------------------
### Haruki.py
* Discord token moved to LaunchHaruki.py
* Added cooldown error 

### LaunchHaruki.py
* Discord token is inserted here

### Admin
* Added `reboot` command (Linux only)
* Added `shutdown` command (Linux only)

### Communicate
* Replaced <time.sleep> with <asyncio.sleep>
* Added cooldown to `at`,` dm`, `dma` (all 10 seconds)

### Fun
* Added minigame called: Guess the Number
* Added command `action`, aliases=`act`
* Added command `emote`, aliases=`emt`
* Added json and requests modules
* Added Class guesstn as the gameplayer
* Added a requirement for tenor api key
* Added cooldown to `about`(10s), `reddit`(3s), `randompicture`(5s), `yeetball`(3s)
* Tweaked `reddit` command

### Help
* Added help for `action`, `emote` and `gtn`

### Music
* Added check_url(new) to YTDLSource 
* Tweaked from_url in YTDLSource
* Renamed check_url to check_title in YTDLSource
* Added comments and debug prints to make it easier to understand
* Added cooldown to `play`, `loop`, `skip`, `view` (all 2 seconds)
* Tweaked `play` command to search source using the new check_url in YTDLSource

#### check_url in YTDLSource class
* Is used to check if the searched query brings back a suitable song
* Song must be at most 30 mins long
* Handles cases where there is no results returned after searched

> Guessing simulator 2k21 ~Haruki

# CODE IS Up till this version 1.5

@ 7/9/2021 HarukiV1.6
--------------------------------------
### Admin (Bot owner only)
* Added `deletesongs` to clear songs in folder in case of errors
* Added `serverlist` to show how many servers is the bot included
* Added `viewdownloaded` to show list of songs inside the music folder

### Fun
* Added `azur` to show images of azurlane boat waifus
* Added `cat` to show images of cats

### Chat (new)
* A chatterbot AI added

> boat wifus ~Haruki

@ 9/24/2021 HarukiV1.7
--------------------------------
### Music
* Added `prandom` to generate a playlist of 10 songs from a text file
* Added `suggest` to suggest a song to be added into the text file foe `prandom`
* `play --suggest` is added to allow music to be played and suggested

#### Known issues
* ChatApi does not work on the raspberry pi server at the moment

> Lost for songs? ~Haruki

@ 10/27/2021 HarukiV1.7.1 (Fixed musicplayer)
--------------------------------
### Music
* Another major rework with how songs are queued
* `loop`, `prandom`, `suggest` has been disabled
* Music folder is further divided into respective server music player

#### Known issues
* ChatApi does not work on the raspberry pi server at the moment
* Songs are processed very slowly, waiting times vary based on song duration
* `viewdownloaded` does not work
* `deletesongs` does not work

#### Minor changes
* profile.txt now requires version and date of released

> I showed you my new mp3 player, please respond 0wO ~Haruki

@ 10/28/2021 HarukiV1.7.2
--------------------------------
### Music
* Direct https:// urls can now be entered into `play` command
* Added `queue`, allows users to queue up songs before playing at one go
* `queue` also allows youtube playlist to be entered, however, entries go up to 10, randomly selected, see `help queue` for usage
* Added `playq`, the command to load in all the songs queued from `queue`

#### Admin
* `deletesongs` and `viewdownloaded` now works, use in server for its downloaded songs
* Added `restart`, shutdowns scripts on windows, restart script on raspberry pi service

#### Known issues
* ChatApi does not work on the raspberry pi server at the moment
* Songs are processed very slowly, waiting times vary based on song duration

> Musicplayer.append(commands) ~Haruki

@ 3/26/2022 HarukiV1.7.3
--------------------------------
### Music
* `queue` now allows playlist from spotify

> Happy New Year!!! Wait what do you mean I am 3 months late?? ~Haruki





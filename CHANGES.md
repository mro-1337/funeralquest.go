# Changes

Releases are numbered major.minor.patch. `fq version` (or `fqedit --version`) shows which one you have, and linked towns compare versions automatically.

## 1.9.19 (2026-12-25)

* **Who's online, and telegrams.**  `O` at your desk shows everyone who's on now, in this town and every linked town, with where they are (at their desk, in the cafe, at the bank...).  Pick someone to:
  * **Send a telegram**: a short message (up to 200 characters) that pops up at the top of their next screen, with `Y` to reply.  If they're in the cafe it shows on the wall straight away.
  * **Invite them to the bar**: their screen says "*Mort* has invited you to the bar to chat", with `G` to go straight to the Pale Horse.
  * Telegrams and invitations to linked towns go over the network within about ten seconds.  (A town on an older version gets a telegram as a letter.)
* **Your stats show your Brass Knuckles and Body Armor**, with what they add and how many nights of fighting they have left (lockpicks, the padlock, the smoke detector and the safe were already there).

## 1.9.18 (2026-12-25)

* **Unwrapping your Christmas present is an event now.**  On the 25th and 26th, `X` at your desk takes you to the present under your tree: a big box in red paper with gold stars, a green bow and a tag from Santa.  You can `S`hake it (it gives a hint about what's inside: keys jingling, metal clanking, paper rustling...), `T`ear off the paper, `O`pen the box, and then `D`ig through the tissue paper at the bottom for **Christmas candy**.  Every box has three or four candies and each one does something: Peppermint Swirl (luck +5), Ribbon Candy (+1 turn), Gumdrops (hit points full), Chocolate Coins (some cash), Fudge (strength +2), Gingerbread Man (karma +3), Licorice Whip (+10 bury points), Rock Candy (+1 hit point for good).
  * **The gifts are random**, and the big ones are rare: tags, a cash card, a **Deathville Casket & Supply Co. gift card** ($500 to $5,000) and lockpicks are the common ones; joke gifts (coffin socks, a lump of coal, a snow globe with a tiny graveyard, a fruitcake) turn up too; Brass Knuckles, Body Armor, a padlock or a fire alarm now and then; gold tags and a safe rarely; and a **new hearse** about one present in fifty.  You never get a second padlock, fire alarm or safe.
  * New pictures: the wrapped present, the box with its paper torn off and light pouring out, the gift card, and a pile of Christmas candy.
* **Christmas decorations in every place in town** (web and BBS door): Yang's (snow on the roofs, lights, a wreath on the doors), the bank (garland, a wreath on the teller's cage, presents, and a Santa hat on the teller), the supply store, the hospital desk and the hospital room, Spirit University (the bust gets a Santa hat), the street of parlors (lights between the lamp posts, wreaths, snow), City Hall, the church, the graveyard (snow and wreaths on the headstones), the rival funeral home, the homes you visit and the embalming room.  They're up from December 1st to 31st like the rest of Christmas.

## 1.9.17 (2026-12-24)

* **The Pale Horse Cafe opens on its keys.**  `C` starts chatting (ESC, or Enter on an empty line, stops), `T` talks to Bertram, `D` buys a drink, `J` plays blackjack with the elves at Christmas and ESC leaves.  What people say still scrolls by on the wall the whole time.  On the web, press C or click the chat box to talk; ESC there stops typing instead of leaving.
* **A jukebox in the Pale Horse** (`K` in the cafe or at the bar).  A dollar plays a song, and it keeps playing while you're in the bar and the cafe (on the web and in SyncTERM); leaving the Pale Horse stops it.  From December 1st to 31st it only plays Christmas carols (Jingle Bells, Deck the Halls, We Wish You a Merry Christmas, Joy to the World, Silent Night); the rest of the year it plays six songs by the town's own bands: Embalmer's Boogie (The Formaldehydes), Pine Box Polka (Eddie Shroud & His Polka Pallbearers), Last Dance at the Wake (Velma Crane), Six Feet of Surf (The Gravediggers), Graveyard Shift Shuffle (Doc Toombs & the Night Crew) and Mourning Coffee (The Lid Lifters).  The carols are public domain and the other songs were written for the game; all of them are played on a little synthesizer.  New picture: the jukebox.
* **City Hall has the Winners Board, the Book of Deeds and the Hall of Legends.**  The Winners Board lists everyone who won a tournament, finished in a season's top three or retired a Living Legend, **in this town and every linked town** (each town sends its own winners when it syncs; towns on older versions just don't show up on it).  Winners from before this version are put on the board from the Book of Deeds and the Hall of Legends.  The Book of Deeds is still at Spirit University and the Hall of Legends at the Graveyard too.
* **Half as much NPC chatter in the cafe**: one line from the computer players (or the TV about them) every 4 hours at most, instead of every 2.
* **Christmas now lasts through December 31st** and is packed away on January 1st (presents are still on the 25th and 26th).
* **No two funeral parlors have the same name**, here or in any linked town (`The Pine Box` and `pine box` count as the same):
  * New players are asked to pick another parlor name if it's taken.
  * Computer players never pick a taken parlor name, and any computer player whose parlor has the same name as another open parlor (a real player's, an older computer player's, or one in a linked town) renames it, and the town hears about it.  Real players' parlors are never renamed.
  * Lots of new funny parlor names for the computer players (Rest In Pieces, Hearse & Hearsay, Rigor Mortuary, Tomb With A View, Croak & Dagger, Remains To Be Seen and many more).
* **A second Christmas present is never a wasted one**: if you still have the Brass Knuckles or Body Armor from the first, Santa brings something else.  The Body Armor present matches its new picture (football pads, a leather helmet and a washboard, with a bow).
* **A bingo win shows a pile of cash** instead of the lottery ticket (the lottery pictures are for the lottery).
* **The bonus letter for doing all three weekly challenges has its own picture**: a big gold BONUS! with party streamers, poppers and confetti (web and BBS door), instead of the lottery ticket.

## 1.9.16 (2026-12-23)

* **New pictures in the game's style** (web and BBS door):
  * **Body Armor** is now football shoulder pads, a cracked old leather football helmet and a washboard for a chest plate, all held together with duct tape.
  * **Top seller of the day**: the letter shows a pile of cash instead of the lottery ticket.
  * **Attacked in your sleep**: the letter shows the person who did it, a man in a black ski mask grabbing for you, instead of the skeleton.
  * **Forever Fragrant** (the coffin air freshener news event) shows a can of Forever Fragrant and a hanging air freshener instead of a rose.
  * **The money bag** is cleaned up: no purple smudge, and no border round the bag.
* **BBS door: pictures with see-through parts draw cleanly on screens with no background** (letters, events, items, the bank).  The door drew them without their mask there, so the colours hidden in the see-through parts showed as a grey box or blobs round the picture (the money bag, the roses, the frat pledge).  This showed in terminals that draw JPEG XL themselves, like GoTerm.
* If you changed `gamedata/events.txt` yourself, the Forever Fragrant event's picture is `flash/stuff/air_freshener.swf`.

## 1.9.15 (2026-12-20)

* **Families now come to see you in your funeral home.**  Behind each customer is one of three new rooms instead of the old random backgrounds (a tree, a chapel, a field of flowers): the viewing room (drapes, a casket under a flower spray, lamps), the arrangement office (bookshelf of catalogs and urns, grandfather clock, lilies and a box of tissues) and the visitation chapel (stained-glass window, flower stands, rows of chairs, a portrait on an easel).  At Christmas they get garland, lights, a wreath and poinsettias (and a little tree in the office).

## 1.9.14 (2026-12-20)

* **Christmas in Deathville.**  From December 1st through the 26th (by the server's clock):
  * **Snow on the town map**, with snow on the rooftops, a snowman, decorated trees, and snow falling on the web.
  * **Santa's Workshop** in the town square (on the map, or `x`).  Sit on Santa's lap and tell him what you want for Christmas; he checks whether you've been naughty or nice and gives you a **candy cane** (once a day: hit points full, luck +2).
  * **A Christmas tree in your office**, with snow outside the window.
  * **A present under the tree on Christmas Day and the day after** (one each day, `Unwrap your present` at your desk): a better hearse, Brass Knuckles, Body Armor, wood, silver or gold tags, cash, or a fruitcake.
  * **Drunk elves at the Pale Horse bar**, and **blackjack** with them: one deck, the elf stands on 17, blackjack pays 3 to 2, double down on your first two cards, 10 hands a day, bets up to $1,000 plus $250 a level.  Walking away from a hand loses the bet.  Bertram wears a Santa hat and tells Christmas stories.
  * **Decorations on every screen**: Christmas lights and holly on the web, and lights and a Merry Christmas on the BBS door's stats box.
  * On **December 27th** it's all packed away until next year.  A sysop who'd rather skip it sets **No Christmas** (`xmas_off`, Add-ons).  To try it out any time of year, start fq with `FQ_TODAY=2026-12-25` (pretends it's that day).
  * New pictures in the game's style: Santa, his workshop, the snowy map, the office with its tree, the bar with the elves, a candy cane and an opened present (web and BBS door).
* BBS door: card suits show as the CP437 suit characters.

## 1.9.13 (2026-12-01)

* **Linked towns are reached at their own address as soon as it works.** A town that linked while it had no working address (its port wasn't open yet, it got an address later, or it was introduced by a town that couldn't reach it) used to stay "reached through" another town for good, even once its address worked. Now, when a linked town announces an address that isn't the one in use, your town tries it (again every 10 minutes if it fails) and goes there directly as soon as the town answers, signed with its own key. The same check lets a linked town move to another host. Only your town needs 1.9.13 for this: older towns already announce their address.
* **Typing a linked town's address in "Link to another Funeral Quest server" switches it to that address**, replacing the town it was reached through.
* **When a go-between can't deliver** ("isn't online right now", "didn't answer"), the message is tried through the other linked towns that know the far town, and the one that works is used from then on.
* **The Network tab tells an announced address apart from the one in use**: a town's own address that isn't used yet is marked "not used yet" under it.

## 1.9.12 (2026-12-01)

* **Music no longer plays on under the next screen's music.** Long sounds that play once (the intro, the church, a funeral, a lost fight) stop when you move on to another scene, on the web and in the BBS door (SyncTERM). On the web every sound is tracked, so a scene's music can't be left running if you click through quickly.
* **Cleaner BBS door pictures.** Every door picture with see-through parts (people, objects, and a few backgrounds such as Spirit University) was made again from the full-size web art: edges no longer pick up dark speckles, see-through spots in backgrounds are filled with the colours around them instead of black, and the JPEG XL pictures are a little sharper.
* **The letter about fighting off an intruder in your sleep shows the battle-won picture** (the money bag), not the ambulance: you won that fight.
* **The town map's music, and every other looping sound, loops without a gap.** The loops were cut from the old Flash files with a moment of silence at each end; they're now trimmed to their exact length with the end flowing into the start (map, sneaking and fight music, the parlor, Yang's, the desk, embalming room, hospital, fire and the rest), and the web plays them with Web Audio, which starts the next pass without a pause.

## 1.9.11 (2026-11-30)

* **Much smaller downloads**: about 24 MB for Linux (was 39), 21 MB for Windows (was 33) and 9 MB for the source (was 12):
  * **The sysop editor is part of fq now**: `fq edit` (or the `fqedit` / `fqedit.bat` launchers, so `fqedit` still works). Each package carried a second 7 MB program for every system. The old `fqedit` programs are deleted by themselves after updating.
  * **The BBS door pictures are a third of the size**: 256-colour PNGs (what Sixel terminals get anyway) whose see-through parts replace the separate .pbm mask files.

## 1.9.10 (2026-11-30)

* **A town you removed has to be let back in by hand.** If a town you took off the Network list tries to link again, it waits as "removed: wants back", and the Network tab asks: **Yes, link again**, **No** (it stays removed; if it asks again you're asked again) or **No, and block it**. This holds even with "Accept link requests automatically" on. Towns taken off the list automatically after 7 days of silence aren't affected.

## 1.9.9 (2026-11-30)

* **Fixed: towns on 1.9.7 or older lost live chat and raid fetches from 1.9.8 towns.** 1.9.8 held those connections open for 50 seconds, but older towns give up after 40, so every one failed quietly and was retried more and more slowly (raids into an older outbound-only town through a 1.9.8 hub could fail). Towns now say how long they'll wait, and towns that don't (older versions) are answered within 25 seconds as before.
* **Time between syncs with linked towns can go as low as 5 seconds** (it was 30 at the least); 0 still means 2 minutes.
* **The Updates tab no longer shows an old "Newest release"** after an update: an answer from before the running version was installed is dropped, opening the Updates tab always asks GitHub for the newest release, and the Status tab asks again when the last answer is missing or more than 10 minutes old.

## 1.9.8 (2026-11-30)

* **`fq net --once` (the BBS timed event) handles updates too**: it tells the sysop when linked towns say a new version is out, checks GitHub, and with automatic updates on downloads the new version and installs it when nobody is in the door (otherwise at a later timed event).
* **A door on its own is a local game.** When nothing keeps the town's network going (no `fq web`, `fq telnet`, `fq rlogin` or `fq net` running, and no `fq net --once` timed event in the last 2 hours), the door plays without the other towns and the main menu says "This is a local game". Players no longer see network error messages: a town that can't be reached just "isn't answering right now" (details go to the sysop's log).
* **Linking warns towns that can't stay connected**: linking from a town with no network address, or with nothing running to keep the network going, shows how to stay connected (keep `fq web` or `fq net` running).
* **Towns are reached only through hubs that work.** A town that can't be reached directly is reached through a linked town only if this town gets through to that hub directly (not one behind a broken proxy, or one that connects out only), and when a hub stops working the next working one is picked automatically.
* **Less network traffic.** Syncs every 2 minutes instead of 30 seconds (new **Time between syncs with linked towns** setting, Network group, 30 seconds to an hour), held-open connections wait twice as long, and chat and letters go out within about 10 seconds.
* **Towns not heard from in 7 days are taken off every town's list** (they can link again any time).
* **Sysop's e-mail address**: asked when the admin password is set up, and on the sysop pages for towns that don't have one yet; needed to link; shown to linked towns' sysops on the Network page (never to players).
* **New: Network port address** (Network group): give other towns an IP address or a different host name for your Network port, e.g. `http://203.0.113.5:8089`. When set, linked towns use it instead of This server's web address (handy when the web address goes through a proxy or a host name that doesn't reach the network port). Changing it is passed on to linked towns by itself.
* **Network settings come right after the Game settings** on the Settings tab, and "Linked servers use the network port only" is now "Other towns connect on the network port only", with a plainer explanation.
* **Switching to https:// offers to make a certificate and restarts the web server in HTTPS mode**, from the Settings tab or after making a certificate on the Security tab.
* **Offline towns can still be visited**: a town that hasn't answered lately (not just towns that connect out only) gets planned visits, carried out when it next checks in. The Network page shows the address each town's sysop gave, with the hub it's reached through underneath.
* **No duplicate names across the network**: new players and name changes are checked against linked towns' players, and an AI player whose name turns up in a linked town takes another.

## 1.9.7 (2026-11-28)

* **AI players talk far less.** All AI players together (and linked towns' AI players arriving over the network) now say at most one line in the cafe every 2 hours, counting the TV reporting on them, put at most one announcement in the Daily Times every 3 days, and make the paper with at most 2 break-in stories a day. They still play as before; it's only what everyone sees that's cut down. **New settings** (AI players group) turn AI chatter off area by area: cafe talk, TV news about them, announcements in the paper, break-in stories in the paper. They're this town's own choice: linked towns don't need to match and there's no vote. The first time 1.9.7 starts, the AI chatter already in the cafe and in old newspapers is thinned out to the same rate (real players' lines and stories are left alone).

* **Linked towns tell each other about new versions.** When one town's update check finds a new Funeral Quest, every linked town hears about it (passed on from town to town), says so in the fq window and in a **New version** Mailbox note, and checks GitHub right away: towns with automatic updates install it as soon as nobody is playing. Only the version number travels; the download always comes from GitHub.

## 1.9.6 (2026-11-28)

* **Joe Johnston's old add-ons are built in**: **Bingo Night** at the church, the **Black Cat** event, and **Brass Knuckles and Body Armor** at Di-Mart (they wear out after nights of fighting). Each can be turned off under **Add-ons** in the settings.
* **Turns no longer carry over.** Unused turns are lost at midnight again (the "Rested days" setting is gone): saved-up turns made the game lopsided. A player who piled up more than a day's turns gets cut back to a full day's worth the next time they log on, with a note saying so.
* **The church's "Say hi" button is gone.**

* **Delete backups** from the list on the News & maintenance tab: each backup has a **Delete** button (it asks first). Also `fq admin delete-backup <file>`.
* **Linked towns are told when a sysop forces maintenance.** Running the daily maintenance by hand starts a new day early, so every linked town's sysop gets a **Maintenance forced** note in their Mailbox: which town, when, with what, and the day it went from and to.

## 1.9.5 (2026-11-28)

* **Networked towns all give new players the same start.** Starting money, luck, hit points, strength, karma and rating must match across linked towns: the defaults, unless a settings vote changed them. A town whose sysop changes one by hand stops playing with linked towns (no shared rankings, raids, chat or letters; votes still go through) until it's put back, and the other towns refuse it too. The Settings tab warns before saving such a change, and the Status tab has **Put back the network's settings**.
* **New towns pick up the network's voted values.** A town linking to a network for the first time switches to the new-player settings its towns voted, and its sysop gets a Mailbox note saying what changed. Towns that don't match aren't allowed to network at all: no syncs, live chat, raids, letters or rankings.
* **Settings votes pass at once when every town agrees.** Otherwise they're decided after 7 days by majority (before, a majority passed them as soon as it was reached). When a vote passes, every town switches by itself; the new-player settings switch even in towns that turned on "Don't apply settings votes".
* **Gravestone puzzle on by default for the admin log-on**, and **new: for opening a parlor** on the web and by telnet, so bots can't make accounts. Turn them off on the Security tab (**No puzzle with the admin password**, **No puzzle for new parlors**). BBS door callers never get the sign-up puzzle.

* **Security settings are on the Security tab.** The admin log-on options, ban rules, admin address limits, "Behind my own proxy" and the RLogin access settings moved from the Settings tab to a **Security settings** box on the Security tab; the HTTPS certificate files are with the HTTPS certificate there, and the backup settings are with the Backups on the News & maintenance tab.
* **Checks for updates every hour** instead of once a day (every 6 hours with automatic updates). Sysops can change it: **Check for updates every (hours)** on the Updates tab, from 1 to 168 (a week).

## 1.9.4 (2026-11-28)

* **Bertram the bartender.** The Pale Horse Cafe has **Talk to Bertram** (he tells funny stories, and now and then a useful tip) and **Buy a drink**, three drinks with random effects, good or bad (luck, turns, hit points, karma, cash, bury points, strength):
  * **The Embalmer's Elbow** ($150): mild.
  * **Grave Digger's Fizz** ($600): stronger.
  * **The Dearly Departed** (1 gold tag): nobody knows what's in it, and it hits hardest either way.
  Bertram pours up to 3 drinks a day. In the BBS door, type `/bar` or `/drink` in the cafe.
* **Edit reports keep secrets.** A password a sysop sets is never written in the report linked towns get (it only says "password: set to a new one"), and a changed e-mail address only says "changed".
* **All the update settings are on the Updates tab now.** **Install updates automatically** is a switch at the top, and the others (don't check for updates, where updates come from, let the service manager restart) are at the bottom. They're no longer on the Settings tab (fqedit and `fq admin config` still have them).
* **The cafe is easier to read on the web.** The town a line came from (a linked town) now shows as a black-on-brown tag, and the dim gray text (times, notices) is a light tan on the brown text box.

## 1.9.3 (2026-11-28)

* **Graveyard quests don't cost turns any more.** Digging, the mausoleum, the ghoul and helping the gravedigger only count against the daily graveyard limit ("Quests left today"), so players who spent their turns waiting for customers can still visit the graveyard. Before, "Quests left today: 4" could sit next to "You're too tired for any more graveyard business today."

* **Automatic updates (off by default).** Settings → Updates → **Install updates automatically**: fq checks every 6 hours, downloads a new version right away (even while people play), and installs it once nobody has been playing for a minute, then restarts on it. Data is backed up first and **Go back** still works. The Updates tab says whether it's on and what it's waiting for.
* **Settings for small servers** (new group **Performance**): how often to sync with linked towns, turning off the always-open live chat connections, and a memory limit. Also, for everyone: the game no longer rewrites its data file when nothing changed (most looks at the game), which saves a lot of disk writes on SD cards and slow disks. See "Running on a small server" in the manual.

* **Edit reports and messages between sysops of linked towns.** When a sysop changes a player by hand (web admin pages, fqedit or `fq admin`), every linked town's sysop gets a **Player edited** note: when, which player, what changed, which town and with what. Sysops can write to one linked town's sysop or to all of them from the web admin pages, and reply to messages. It all arrives in the **Mailbox** tab (formerly Notes), which also has the forgotten-password and Contact notes.

* **Hide the Admin link** (Security tab): the web log-on page no longer shows it; the sysop pages still work at `/sysop`.
* **Puzzle with the admin password** (Security tab): logging on to the sysop pages also asks for the letters on a "prove you're among the living" gravestone, which slows down password-guessing programs.

## 1.9.2 (2026-11-27)

* **E-mail addresses, forgotten passwords and notes for the sysop.**
  * Signing up on the web or by telnet asks for an e-mail address, used only to send back a forgotten password. Players without one are asked when they play (they can skip it), and can change it under **Stats → E-mail**.
  * **Forgot your password?** under the web log-on (or `FORGOT` at the telnet prompt) leaves the sysop a note with the logon name, how to reach the player and anything that proves the parlor is theirs.
  * **Contact the sysop** (or `CONTACT` by telnet) sends the sysop a message with a name and e-mail address.
  * Both sit behind a "prove you're among the living" puzzle: colored letters and numbers carved on a gravestone (big colored block letters on telnet).
  * Notes are saved as `data/operator/<date>.operator.msg.txt`. The sysop is told on the web admin pages (Status and the new **Mailbox** tab) and in the window of a running `fq web`, `fq telnet` or `fq net` ("Push R and Enter to read it"); `fq admin notes` lists them.
  * Passwords are stored scrambled, so the sysop sets a new one (Mailbox tab, or `fq admin password <logon> <new password>`) and e-mails it; the Mailbox tab's **E-mail them** button writes the e-mail out.
  * Sysops can see and edit players' e-mail addresses.

* **Update without the web server.** `fq -update` checks GitHub, downloads and installs the newest version in one go. And in the window of a running `fq net` (the shim door-only BBSes run), `fq telnet` or `fq web`, type **`update`** and press Enter: it installs the newest version and restarts itself on it (`check`, `undo`, `version` and `help` work too). The data folder is backed up first and never changed, as with the web Updates tab.

* **Linked towns are never banned.** A few wrong passwords on a friend's web game banned your address there, and that also cut your game server off from their town (they're often on the same address). Now the addresses linked towns use (where their signed messages come from, and what their host names point to) are never temporarily banned, and any ban already on one is lifted within a few minutes. The block lists still apply.

* **Gentler retries when a linked town is down.** A town that can't be reached was tried again every 2 minutes forever (and its chat and raid-step connections every minute). Now each failed try waits longer: 2 minutes, then 4, 8, 15, 30 and at most an hour (chat and raid-step connections: 30 seconds doubling up to 30 minutes). As soon as that town gets in touch again, it's tried right away, and **Sync now** on the Network tab always tries at once. The log says when the next try is, and when the town is reachable again.

* **New guide: `UPDATE-PERMISSIONS.md`**, how to fix permission errors when updating (Linux and Windows).

## 1.9.1 (2026-11-27)

* **Every parlor shows up in every town, even between towns that can't reach each other.** Two towns that both connect out only (behind firewalls, or door-only BBSes) couldn't see each other at all. Now a linked town that can be reached passes their messages on: it introduces them to each other (shown as **through Deathville** on the Network tab), and rankings, Rival parlors, chat, letters, news, settings votes and live raids all work between them through it. Messages stay signed by the town that wrote them, so the town in the middle can't fake or change anything. Live raids need both towns online at the time; otherwise their players are offered for a night raid as before. New setting **Don't pass on messages for other towns** (Network) for sysops who'd rather not.
* **Door-only BBSes stay in touch.** The BBS door now checks in with linked towns when a caller comes in and when they leave, so players, chat, letters, news and night raids flow even when no `fq net`, `fq web` or `fq telnet` is running. New: `fq net --once` checks in once and exits, for a BBS timed event every 10 to 15 minutes. (When a network program is running, these check-ins step aside.)
* **Welcome screen for BBS door, telnet and RLogin callers.** Before the game starts, callers see the same title as the web log-on page: the gold Funeral Quest logo over the graveyard with the running skeleton (as a picture on terminals that show JPEG XL or Sixel, such as SyncTERM; as ANSI art on the rest), with a box underneath showing the **version**, the town's name, how many parlors are open and who's playing, and the credits. Press any key to go on (it goes on by itself after 30 seconds).
* **New guide: `CADDY.md`**, a simple step-by-step for running the web game behind Caddy, including the fix for a town that shows as "outbound only".

## 1.9.0 (2026-11-27)

* **The web log-on no longer invites browsers to fill in saved passwords.** When the game runs in a folder of a BBS's own website, browsers and password managers offered (or filled in) the caller's saved BBS log-on, so a caller could hand their BBS password to the game without noticing. The log-on and new-player forms now ask browsers and password managers (Chrome, Safari and Keychain, Firefox, 1Password, LastPass, Bitwarden, Dashlane) not to fill them in.
* **The hospital does something.** In the original it was only where you woke up after losing a fight. Now:
  * **Hit points matter between fights.** You fight with the hit points you have (wounds from earlier fights and from the graveyard carry over), and at 0 you can't break into anyone's parlor until you're patched up or a new day starts. A night's sleep heals everything. Defenders are always rested. To go back to the original rule, where everyone starts every fight at full strength, turn on **Heal before every fight**.
  * **Get patched up:** the nurse heals you all the way for gold tags. 1 the first time each day, 2 the second, 3 the third, so fighting all day gets expensive.
  * **The morgue:** once a day, slip the morgue attendant 2 gold tags for a tip on families who haven't found a funeral home yet: 2 extra customers today.
  * **Volunteer:** once a day, spend a turn sitting with patients for karma (and sometimes a grateful patient gives you a wood tag). Also a new weekly challenge.
  * **Visiting hours:** once a day, visit a rival who lost a fight today. **Bring flowers** (karma for you, luck and a get-well letter for them) or **unplug something** (they lose 1% of their Bury Points, up to 50, and you get half; it costs twice the usual karma for a bad deed, the nurse catches you one time in four, and you can't do it to anyone far below your level).
  * New settings group **Hospital**: patch-up cost, morgue tip cost and customers, karma for volunteering, and Heal before every fight. They're shared rules, so linked towns compare them.
* **Update from the web admin pages.** A new **Updates** tab checks the project's GitHub Releases page and installs a new version with one click: it downloads the package for your computer, backs up the data folder, keeps a copy of the old version (with a **Go back** button), leaves `data` alone, keeps any game text you've edited (saving the new one as `.new`), and restarts on the new version. The Status tab says when a new version is out; the game checks once a day. Without the web server: `fq update`, `fq update --check` and `fq update undo`. Running `fq telnet`, `fq rlogin` and `fq net` restart onto the new version by themselves once nobody is online. New settings group **Updates**: turn the daily check off, get updates from another GitHub project, or let your service manager do the restarting.
* **Night raids on towns that can't be reached directly.** Linked towns that only call out (a BBS behind a firewall, say) used to have no raid targets. Their players now show in **Rival parlors** marked "night raid". You plan the raid (steal, fight or arson; arson is paid up front) and it's saved and handed to that town the next time it fetches news. That town runs the whole raid against its player at once, and the result comes back on a later fetch: your spoils, letters for both of you and the news. If the town doesn't fetch within 3 days, the raid is called off and anything you paid is refunded.
* **The cafe keeps a chat wall.** When you walk into the cafe you see the last 30 lines of talk from the past two days, not just what's said while you're there.
* **Color codes work in announcements.** An announcement like `` `9Kungfu Charlie is back! `` now shows in color in the newspaper (on the web and in the door) instead of showing the code.
* **The door's rankings fit their columns.** Long town names in City Hall's rankings (players from linked towns) are cut off with "..." instead of wrapping onto the next line.
* **City Hall is on the town map**, next to Di-Mart, and you can click it like any other building.
* **Sidewalks on the map.** Your parlor, the rival houses and Spirit University now have sidewalks to the street instead of sitting in the middle of the grass, and the white paths by the cemetery are sidewalks too: gray concrete squares in the same speckled stone as the streets.
* **Cleaned up crude content.** Jokes about incest, pornography, nude photos of bodies and similar were rewritten across the waiting-room lines, random events, karma messages, ratings and news blurbs. The "naked pictures of a body" risk is now **Grandma's gold tooth**. Lovers and spouses of the deceased are now always about the same age. If you've edited `gamedata/risks.txt`, `events.txt`, `karma.txt`, `ratings.txt` or `news_blurbs.txt`, copy your files back after upgrading, or compare them with the new ones.

## 1.8.2 (2026-11-27)

* **Every picture checked against what's happening, and seven new ones drawn.** Each picture the game shows (sales, risks, random events, letters, the graveyard, the church, raids, fires) was compared with the text it goes with. Where nothing fit, new art was made in the game's own style, mostly from the game's own drawings:
  * **Keying a rival's hearse** now shows that hearse with "LOSER" scratched down the side (it used to show a dog dragging a hand out of a grave).
  * **The dust storm** event shows your parlor lost in blowing dust, tumbleweed and all (it showed the parlor on a clear day).
  * **The graveyard** got its own cast: the **ghost of Old Mortimer** in the mausoleum, a **ghoul** with glowing eyes to hunt, **Digby the gravedigger** (who is also the groundskeeper who catches grave robbers), an **open grave** with shovel and lantern for digging, and a **sea captain's treasure chest** for the big find. The bony hand shows the skeleton, a curse shows the ghost, headstones are read by night, and tending the graves shows fresh roses.
  * **Raising the dead gone wrong** ("You raised something all right!") shows the ghoul.
  * **Fire letters** show the fire when the fire did damage; the smoke detector picture is kept for when the detector saved the day.
  * Random events with no picture of their own got fitting ones: the software upgrade and the computer game at your desk, forgotten taxes with money flying off, "being watched" with the prowler, charging kids to see a body with a money bag.
  * Retiring shows the parlor your heir is taking over.
* If you've edited `gamedata/risks.txt` or `gamedata/events.txt`, copy your own files back after upgrading and, if you want the new pictures, change: the "key hearse" `success_url` to `flash/hearse/hearse4_keyed.swf`, the "cast spell" `fail_url` to `flash/people/ghoul.swf`, and the duststorm event's `set_pic` to `flash/places/duststorm.swf`.

## 1.8.1 (2026-11-27)

* **Every screen fits the window, with nothing to scroll.** The web game no longer makes you scroll to reach the buttons or to read a message. The picture sizes itself to the window, and when a message is long the picture gets smaller to make room for it (and on short screens the side panel packs itself tighter), so the whole message and the buttons are always in view. The text box is only as big as it needs to be, with the buttons right underneath. The only things that still scroll are the ones that can't fit any other way, inside their own box: the cafe's chat log, a very long newspaper page and long ranking lists. Checked on every screen at 1280x720, 1366x768, 1120x873 and 1920x1080.
  * **Stats** is a compact two-column sheet instead of one long list.
  * **Challenges** opens as its own full-width page (and a full page in the door) instead of squeezing into the text box.
  * Rankings, Rival parlors' list, the challenges page and the newspaper hide the empty text box under them, so the newspaper gets the whole screen; the side panel and title bar are tighter.
  * The **log-on page** fits too: smaller artwork and a two-column "New mortician" form.
  * Phones and very small windows still scroll normally.
* **Fixed:** letters with no picture of their own (the top-seller and top-parlor letters, letters from other players and from linked towns, returned mail) showed a broken picture. They now show the desk, and the top-seller and top-parlor letters show a prize picture.
* **Fixed:** on the town map, the name that pops up when you point at a building was cut off for buildings at the top edge (Spirit University, the Graveyard). Names now show under buildings along the top, and line up with buildings at the left and right edges, so they always stay on the map.

## 1.8.0 (2026-11-26)

**Upgrading is safe:** the first time 1.8.0 starts, it zips your whole `data` folder into `data/backups/fq-before-upgrade-1.8.0-<date>.zip`, then adds the new fields to your players. Nothing is removed or reset: names, logons, passwords, Bury Points, tags, cash, stats, rankings, letters and settings all stay as they were. New settings get their defaults. (Going back to 1.7 later? Restore that backup: an older version would quietly drop levels and challenges when it saves.)

* **Levels 1 to 60.** Players earn experience from every Bury Point they earn and from weekly challenges, and climb from level 1 to 60. A new title every 10 levels, shown in rankings, the stats screen and the side panel: Gravedigger, Undertaker (10), Embalmer (20), Mortician (30), Funeral Director (40), Master Mortician (50), Living Legend (60).
  * Each level pays gold tags (more at higher levels) and a full heal. Every 10 levels the player has time for one more customer a day. Reaching a new title makes the paper (and linked towns' papers).
  * **Leveling pace** (setting, 100 = normal): playing a few times a week reaches level 60 in roughly two to three months. 50 is twice as fast, 200 twice as slow.
  * **Catching up:** players below the town's average level earn 10% more experience per level behind, up to double, so latecomers and returning players close the gap.
  * **Fair fights:** nobody can break into, fight or burn the parlor of a player more than 15 levels below them ("Raid level gap"; 0 turns it off). Raiding up is always fine. This also applies between linked towns on 1.8.0, and to AI players.
  * **Existing players** start at the level their Bury Points earn, up to level 40, so veterans get a head start but still have to earn the top titles.
* **Retire and start a dynasty.** At level 60 a Retire button appears at the desk. Retiring puts the parlor in the **Hall of Legends** (the graveyard's "Legends" button, and under the rankings on the log-on page), announces it in the paper, and the player carries on as their heir: "Earl Hatch Jr.", then "III", "IV" and so on, at level 1 in the same parlor with the same logon, plus a family heirloom they pick:
  * The family appointment book: +2 turns every day (up to 3 times)
  * Grandpa's psychology notes: start one psychology level higher (up to 2)
  * The family hearse: each heir keeps the hearse
  * The old padlock and smoke detector: each heir starts with both
  * The family ledger: +2% profit on every sale (up to 3 times)
  * Lucky rabbit's foot: luck never drops below 30

  Heirlooms add up from generation to generation. Players who'd rather not retire can keep going as a Living Legend.
* **Weekly challenges.** Every Monday each player gets three challenges, picked from: bury customers, make sales close to the customer's limit, answer the ghost's riddle, beat the ghoul, dig up graves, tend the graves, win fights, steal tags, donate at church, talk in the cafe, buy tags at the bank. Each one pays experience and a gold tag, and all three pay a bonus (experience, 2 gold tags and 5 luck). See them, and your level progress, under **Challenges** at the desk. "No weekly challenges" turns them off.
* **Rested turns.** Turns you don't use carry over, and every day you miss adds a day's turns, up to 3 days' worth ("Rested days"; 0 = the original rule, unused turns are lost). Players who can't play every day still get a full session.
* **Optional seasons** ("Season length", off by default). Every so many days the town's top three by Bury Points earned that season get bonus experience and a place in the Book of Deeds, the winner gets a season trophy, and the season race starts over. City Hall gets a Season standings button. Seasons never reset levels, Bury Points or dynasties.
* **Automatic backups.** Every week (setting "Backup every", Security tab) the data folder is zipped into `data/backups`. The last 8 are kept ("Backups to keep"); backups made before an upgrade or by hand are never deleted. Back up any time with **Back up now** (web admin, News & maintenance tab, which also lists the backups), `fq admin backup`, or fqedit's News and maintenance menu. `fq admin backups` lists them.
* The admin player list shows levels, and the player editor can set a player's experience (which sets the level).
* Graveyard buttons got shorter names so they all fit on a door caller's screen.
* **Long lists scroll.** Rankings, network rankings, Rival parlors' list of parlors to visit, and the rankings on the log-on page now scroll inside their own box with a visible scroll bar, while the title and column headings stay in place. The box grows to fit the window. In the admin pages, the Players, Bans and Network tables do the same. (Door callers already get long lists a page at a time with "more".)

## 1.7.0 (2026-11-26)

* **Network news.** Newspaper stories are now printed in every linked town's Funeral Times, marked with the town they came from (e.g. `[Gravesend] Bobby makes a perfect sale...`). That covers announcements (players' and AI players'), crimes, fires, perfect sales, new parlors, name changes, the graveyard robber, City Hall notices and tournament winners. Each town's random daily flavor stories stay at home, and a fight with a visitor from another town is reported once, by the visitor's town.
  * It works with towns that can only connect out: stories go both ways in every sync, whichever town makes it.
  * Each story is printed once, even when two towns sync at the same moment, and stories aren't passed on second-hand (every linked town gets them from the source).
  * New setting "Turn off network news" (Network tab) keeps your paper to yourself and stops printing other towns' stories.
* **Rival parlors shows every linked town.** "Look" in Rival parlors now lists the parlors in every linked town you can raid right now, together with your own town's, biggest first, with the town each one is in. (Visiting someone in another town by name already worked; now you can see who's there.) Towns that can't be reached at the moment, and players under police protection in your town, are left off.
* **A bigger, sharper town map that fits the window.** The map picture lost the black border and frame baked into it (the page draws its own frame now), so the town itself is wider. It's redrawn at 1.4 times the size, sharpened, with slightly richer color. It never grows taller than the browser window, the big empty text box under it is now one line ("Where to?"), and the buttons sit right below, so the whole map and every button fit at 100% zoom. The click spots were moved to match.
* Browsers now pick up new pictures and page updates right away after an upgrade, instead of showing cached old ones for up to a day.
* **Fixed:** color codes showed as text (like `` `w ``) in the side panel of the church and graveyard in the web game. The panel now always shows plain text.

## 1.6.0 (2026-11-26)

* **AI players.** Computer-run parlors live in town (3 by default, up to 8; setting "AI players"). Each town makes up its own: random names (Mabel Toombs, Otis Bonesteel, Ima Plotz...) running randomly named parlors (Dead & Breakfast, Six Feet Under Inc, Graves & Sons...), each with one of eight personalities for what they say in the cafe and the paper. They do what players do: sell funerals, buy tags, padlocks, smoke detectors, safes and lockpicks, train at Spirit University, break into parlors, steal tags, fight, now and then hire the Twins, talk in the Pale Horse Cafe, and put announcements in the Funeral Times. Players can raid them back, and an AI player remembers who broke in last and goes after them.
  * **They're kept weaker than real players:** they work only part of a day ("AI skill", 70% of a day's turns), sell like a player with no psychology training, never get the daily top-seller or top-parlor bonuses, never train past the town's average human player, raid at most once a day, only raid parlors at least half their size, and each player can be raided by AI players at most once a day. Beaten AI players stay down for the rest of the day.
  * "AI players don't attack" and "AI players stay quiet" turn off their raids and their talking. Lowering "AI players" closes the extra AI parlors (raising it again reopens them with their old scores).
  * They're never "online", can't be logged into, and show as "(AI player)" in the admin player lists. They move every 8 to 30 minutes while the game is running (web, telnet, or a door caller playing).
* **Cash is worth something.** The original gave every parlor starting money that nothing used.
  * **Net profit from each sale:** after operating costs and insurance, a funeral home keeps about 6 to 15 percent of the bill (the real-world range), so each sale pays a random profit in that range as cash, plus 2 percent for a sale close to the customer's limit. The sale screen shows the profit and its percent. Settings: "Lowest profit per sale" and "Highest profit per sale".
  * **The bank sells tags for cash:** wood $500, silver $1,000, gold $2,000 by default ("Tag prices at the bank"; 0 stops sales of that kind).
  * Cash shows on the stats screen, beside the Bury Points in the web game, and on the door's side panel.

* **The church does something.** In the original, Father Smyth only said hi. Now:
  * **Karma counts.** Stealing tags, hiring the Twins (here or in a linked town) and digging up graves cost karma ("Karma lost per bad deed", 2 by default).
  * **Donate** wood, silver or gold tags for 1, 2 or 4 karma, up to a daily limit (8 by default).
  * **Confession**, once a day for players below 50 karma: costs wood tags (2), gives back karma (10, never above 50).
  * **Blessing**, once a day for players with good karma (70+): adds luck (3).
* **The graveyard is open.** Click the cemetery on the town map (or press G in the door). The original's graveyard button was "removed until I have a use for it"; here are the uses:
  * **Dig up a grave**: wood, silver or gold tags, or rarely a sea captain's chest with gold and Bury Points. Or nothing, the groundskeeper (pay him off with a tag or lose luck, and maybe make the paper), a bony hand (hit points), or a curse for players with wicked karma. Luck helps. Digging costs karma.
  * **Explore the mausoleum**: the ghost of Old Mortimer asks a riddle. Right answer: Bury Points and luck. Wrong: luck goes down.
  * **Hunt the ghoul**: strength and luck decide it. Win Bury Points, karma and sometimes a gold tag; lose and you lose hit points (never down to 0).
  * **Help the gravedigger**: a few wood tags, sometimes a silver one.
  * These four cost a turn each, up to "Graveyard quests per day" (4 by default; 0 closes the graveyard).
  * Free: **tend the graves** once a day (+1 karma, sometimes a dropped tag), **read headstones** (one in eight is an "X marks the spot" hint for your next dig), and **biggest plots**, the parlors that have filled the most graves.
* New settings group **Church & graveyard** in the web admin, fqedit and `fq admin`. These settings are shared rules, so linked towns compare them and can vote on them. Towns updated from 1.5.0 get the defaults.
* The "Casket points" and "Plot points" settings now say they have no effect. They belong to the original's first, simple sale; the sale the original later switched to (and this port uses) scores by price and the trade bonus.
* Towns still on 1.5.0 are told to update, since 1.6.0 has new shared settings.

## 1.5.0 (2026-11-26)

Windows and Linux builds, and a source archive. (macOS and BSD: build from the source with ./build.sh.)

* **Towns that can't be reached can be raided.** An outbound-only town now fetches raid steps from the towns it links to, keeping a waiting request open, the same way it gets chat. When someone breaks in, picks a lock, steals, fights or sets a fire there, the step reaches it within a fraction of a second. It referees the step with its own rules on its own player and sends the result back. Outbound-only towns are now full members of the network while they're online; they're only marked "outbound only and not online right now" when their server is off.
* **A wrong web address no longer breaks a link.** Every town now fetches its raid steps (not only towns with no address), so a town whose address doesn't work from somewhere still gets chat, letters, rankings and raids there. The Network tab says which address isn't working and what to check.
* **A separate network port with the web server.** `fq web` now opens the **Network port** setting too (before, only `fq telnet`/`fq net` did). It's a port just for other Funeral Quest servers, so towns whose web game sits behind Caddy or another proxy can link without routing the network through it.
  * **"Linked servers use the network port only"** (a setting, a checkbox on the Network tab, and a switch in fqedit). The address given to other towns switches to the network port by itself, the web port stops answering other servers, and linked towns are told the new address.
  * **"HTTPS on the network port"**: the certificate is optional there. The default is plain HTTP (messages are signed either way); turn it on to use the town's certificate.
* **The web game and admin pages work in a folder** behind a proxy, e.g. `https://example.com/funeralquest/` with Caddy's `handle_path`. Linking to a town at such an address (with or without the trailing slash) works for syncing, real-time chat and raids. The README has Caddyfile examples.
* **Introductions only pass on addresses that work.** A town only introduces towns it has actually reached in the last 30 minutes, so a mistyped or unreachable address isn't spread around the network.

## 1.4.0 (2026-11-26)

Windows and Linux builds. (macOS and BSD: build from the included source with ./build.sh, or use 1.3.0.)

* **Introductions: the network fills itself in.** Linked towns tell each other which other towns they're linked to. When you link to one town in a network, your town sends link requests to the rest. Towns that follow introductions (the normal setting) accept each other by themselves, so every town ends up linked to every other with nobody clicking anything.
  * Linking checks that each introduced town answers with exactly the ID it was introduced with, so a lying introducer can't send you to an impostor.
  * A town you removed or blocked is never brought back by an introduction.
  * New settings: "Don't follow introductions", "Don't introduce my links", and "Accept introduced towns automatically" (for towns that connect out only).
  * Link requests show which linked town introduced them. Introductions waiting to be followed are listed on the Network tab and in `fq admin links`.

The 1.3.1 fixes below were never released on their own; they're part of 1.4.0.

## 1.3.1 (folded into 1.4.0)

* **Fixed: linking to a town that uses HTTPS** (for example with a self-signed certificate) failed with "bad answer from the other server" unless you typed `https://` in front of its address. Without `http://` or `https://`, the game now tries both.
* **Fixed: a town showed as "not reachable / outbound only"** even though your server was reaching it fine, when that town hadn't set its own web address. A town you can reach is now always shown as reachable, and its players can be raided. (Its sysop should still set **This server's web address** so the towns can reach each other in both directions.)
* The admin Status tab warns when this server is linked but its web address isn't set.
* The "Request came from ..." note no longer stays on towns that were accepted (automatically or by hand).
* **Sturdier network answers.** Every answer between towns now has an exact length (no chunked encoding, which some proxies, firewalls and antivirus web filters break). An answer whose connection drops right after it's complete is accepted when its signature checks out.
* **`fq admin test-link <address>`** checks the way to another town step by step (name lookup, port, Funeral Quest ID, sending a message) and says what's wrong.
* Linking: clearer messages when linking fails. Before linking, the game checks that the address really is a Funeral Quest server. If it isn't, the message shows what answered instead and how to check the address. An answer cut off by a proxy, firewall or antivirus web filter is reported as such, instead of "bad answer from the other server".

## 1.3.0 (2026-11-26)

* **Real-time network chat.** Every linked server keeps a "listen" request open on each of its links, so a line said in one town's Cafe shows up in the others in well under a second (about 0.1 s in testing). It works even when only one side can reach the other. Chat inside a town is real time too: door callers see new lines within a quarter second, and the web page gets them the moment they're said.
* **Version check.** Linked towns exchange their game versions and tell both sysops who's behind and needs to update ("Gravesend runs an older version (1.2.0, you have 1.3.0). Gravesend's sysop needs to update.").
* **Game settings check.** Linked towns exchange their game rules (turns, starting stats, scoring, odds and limits) in every signed handshake. Each sysop sees which settings differ, with "here" and "there" values, and can copy the other town's values one at a time or all at once. You'll find it on the web sysop pages (Status and Network tabs), in fqedit, with `fq admin links`, and in the server log.
* **Settings votes.** A sysop can propose their town's game settings to every linked town. Each other sysop is asked to accept the settings from that town. When more than half of all the towns in the vote agree (the proposing town counts as a yes), every town switches to them. Votes are signed by each town, and every town checks the signatures itself before applying a result. A town can opt out with "Don't apply settings votes". Votes end after 7 days.
* **Auto-accept for links** has its own switch on the web sysop Network tab (it was already a setting, and in fqedit).
* `fq version`, `fq admin propose`, `fq admin votes`, `fq admin vote`, `fq admin use-theirs`.
* **Web admin, complete.**
  * Every setting is on the web admin Settings tab, including the new **Server** group: ports, listen address, HTTPS certificate and key, proxy, and sound. These used to be command-line switches only; the switches still work and override the settings.
  * The game's log-on page has an **Admin** link.
  * First-time admin setup works in the browser with a one-time setup code that only appears on the server.
  * The Status tab shows who's playing.
  * The admin pages can be turned off from the web.
* **Linking without the web server.**
  * `fq telnet` now runs the network link too, and can open a network-only port (`net_port`) for other towns. For BBSes that only run the door, the new `fq net` runs just the network.
  * Towns with no open port at all can link **outbound only**. They get chat, rankings, letters, votes and version and settings checks by connecting out. Other towns list them as "outbound only", and their players can't be raided from other towns.
  * Only one program per town does the network work at a time; the others stand by.
* **RLogin.** Built on the rlogin kit's methods.
  * A BBS can send callers in over RLogin with a gateway secret: Synchronet `rlogin_gate`, Mystic `IR`, or any BBS with outbound RLogin. Players can also connect straight from SyncTERM with their own logon and password.
  * The swapped name/password fields (Synchronet, SyncTERM "RLogin"/"RLogin Reversed", Mystic) are handled by value, so either order works.
  * Only trusted hosts may connect, a name alone is never trusted, and failed log-ons count toward the game's bans.
  * Gateway callers are the same players as door callers from that BBS.
  * It runs in `fq telnet`, or on its own with `fq rlogin`. Setup files are in `extras/rlogin/`.
* **Self-signed HTTPS certificate.** One click on the web admin Security tab, in fqedit, or `fq admin make-cert`. The web address switches to https by itself, and linked towns are told.
* **HTTPS between towns.** Linked servers accept a self-signed certificate the first time and then pin it, refusing a different one later.
* Web game: one request at a time per player session (two fast clicks could step on each other before).

## 1.2.0 (2026-11-25)

* **Raids between linked towns.** Players can break into parlors in other towns, pick their padlocks, steal tags, fight the owner and hire the Twins to burn them out. The defender's own server referees with the normal rules, so linked servers still never change each other's players directly. Both ends cap what the other claims, each player can be raided from out of town at most 3 times a day, and sysops can turn it off (`net_raids_off`).
* **Builds for every system.**
  * Windows: 64-bit, 32-bit and ARM.
  * Linux: x86-64, 32-bit, ARM64 and Raspberry Pi.
  * macOS: Apple Silicon and Intel.
  * FreeBSD (x86-64 and ARM64), OpenBSD and NetBSD.

  fqedit now runs on macOS and the BSDs too. The downloads are split by system.

## 1.1.0 (2026-11-25)

* **fqedit**, a separate full-screen sysop editor (Windows 32/64-bit and Linux). It edits settings, players, game texts, news, maintenance, security, network links, the web sysop password and the logs.
* **Web sysop pages** at `/sysop/`: the same tools in a browser, behind a sysop password.
* **Security**: block lists for IP addresses and host names (`data\blocklist_ip.txt`, `data\blocklist_hosts.txt`) and a never-block list. Automatic temporary bans for telnet attack bots, failed log-ons and connection floods, getting longer each time. The web server is hardened (CSP and security headers, rate limits, timeouts, no directory listings, constant-time log-on, built-in HTTPS, CSRF-proof sysop sessions).
* **Funeral Quest network**: link your town to other servers by address and port. Linked towns share Cafe chat, network rankings and letters. Messages are signed with Ed25519, and linked servers can't change anything on yours.
* Game texts and settings changes take effect in running servers within seconds, without a restart.
* Fixed: "thrown by a house" now says "thrown by a horse".
* Fixed: the picture could stay blank on some screens (seen on a teenage boy customer). The door now checks that the terminal has received each picture before drawing it and re-sends any that didn't arrive. It also redraws the picture after a full-page screen.

## 1.0.0 (2026-11-24)

* First Go release: BBS door (DOOR32.SYS, JPEG XL pictures for SyncTERM with a Sixel fallback, SyncTERM sound), web version with the original Flash look, stand-alone telnet server, Windows 32/64-bit and Linux.

<p align="center"><img src="images/byway.png" width="116" height="116" alt="Byway's fox"></p>
<h1 align="center">Byway Browser</h1>
<p align="center"><b>The internet, by a quieter road.</b><br>Fewer ads, less tracking and a lighter load on your PC.</p>
<p align="center"><a href="https://github.com/fitzy453/BywayBrowser/releases/latest/download/BywayBrowser-win-x64.zip"><img src="images/download.svg" width="290" alt="Download Byway for Windows"></a></p>
<p align="center"><sub>Free to download &nbsp;·&nbsp; Windows 10 and 11 &nbsp;·&nbsp; about 6 MB &nbsp;·&nbsp; <a href="#set-off-in-three-steps">how to install it</a></sub></p>

<p align="center"><img src="images/start.png" alt="Byway's start page: a search box and your favourite sites above a winding road at sunset"></p>

## Why take the byway?

Most people browse on the motorway. It's crowded, there are billboards down both sides, and
somebody writes down every exit you take.

A byway is the other road: the calm one that still gets you there. Your usual websites and your
bookmarks come with you. The noise stays behind.

## Fewer billboards

Byway stops ads and trackers before they reach your screen. There's nothing to add and nothing to
set up. A small shield counts what it caught, and if a page ever misbehaves, one click lets that
site through.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/blocked-dark.svg">
  <img src="images/blocked-light.svg" width="100%" alt="Bar chart of ad and tracker requests Byway stopped when opening one page: weather.com 85, theguardian.com 18, cnn.com 16, forbes.com 12, espn.com 9, dailymail.co.uk 8, independent.co.uk 7, usatoday.com 3">
</picture>

## A lighter load

A browser shouldn't slow down everything else on your PC. Byway was built to use less memory. Tabs
you haven't looked at for a while doze off, then come back when you click them. Start a game and
Byway steps out of the way.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/memory-dark.svg">
  <img src="images/memory-light.svg" width="100%" alt="Bar chart of memory in use with the same ten pages open: Byway 227 MB, Edge 385 MB, Brave 392 MB, Chrome 421 MB">
</picture>

<sub>[How we measured both charts](#how-we-measured)</sub>

## Room for two

Put any two pages side by side. Follow a recipe while the video plays, compare two prices, or keep
the map open while you read the directions.

<img src="images/split.png" alt="Two pages side by side in one Byway window: a trail guide on the left and its map on the right">

## You'll never lose your way

Press **Ctrl+K** and type whatever you remember. Byway looks through your open tabs, your bookmarks,
your history, and even the words inside pages you've read. That search happens on your PC and
nowhere else.

<img src="images/find.png" alt="Byway's search box finding a page by a word inside it, along with matching tabs and commands">

## Make the road yours

Sunset or moonlight. Dark or light. Tabs along the top or down the side. Pick what feels right the
first time you open it, and change your mind whenever you like.

<table>
<tr>
<td width="50%"><img src="images/moonlight.png" alt="Byway with the moonlight scene and its tabs down the side"></td>
<td width="50%"><img src="images/light.png" alt="Byway in its light look"></td>
</tr>
</table>

## Turn down one tab, not the whole room

Every tab gets its own volume, so a loud advert can't drown out your call. When a tab you're
watching starts to play, Byway can lower the others for you.

<img src="images/sound.png" alt="Byway's Audio Studio with a separate volume slider for every tab">

## More good stops along the way

| Stop here | And you get |
|---|---|
| **Keep work out of home** | Workspaces hold separate logins, so you can use two accounts on the same site in one window. |
| **Easy on the eyes** | Darkens bright websites and leaves photos and videos alone. |
| **Read in peace** | Reader mode strips an article down to the words and pictures. |
| **Any language** | Translates a page in place, so it still looks like the page. |
| **Videos that follow you** | Pop a video into a small window that stays on top while you do something else. |
| **Passwords that stay home** | Saved and filled in from an encrypted vault on your own PC. |
| **Watch for bad turnings** | Warns you before known scam and malware sites open. |
| **Bring your extensions** | Many extensions from the Chrome Web Store work here. |
| **Your other PC, too** | Share bookmarks and open tabs through your own OneDrive, Dropbox or Google Drive folder, locked with your passphrase. No account needed. |

## Set off in three steps

1. **[Download Byway](https://github.com/fitzy453/BywayBrowser/releases/latest/download/BywayBrowser-win-x64.zip)**, right-click the file and choose **Extract All**.
2. Open the new folder and double-click **Install Byway**.
3. Byway opens and shows you around. Choose which bookmarks to bring from the browser you use now, copy your history and passwords, pick a look and make Byway your main browser. Skip anything you like.

<table>
<tr>
<td width="50%"><img src="images/setup-bring.png" alt="Setup, step two: tick the bookmarks and folders you want to bring from your old browser"></td>
<td width="50%"><img src="images/setup-look.png" alt="Setup, step three: pick a look, tab position, start page and search engine"></td>
</tr>
</table>

> [!NOTE]
> Windows may say **"Windows protected your PC"**. Byway is new and isn't signed with a paid
> certificate, so Windows doesn't recognise it yet. If you're happy to go on, click **More info**,
> then **Run anyway**.

## Questions

**Will my usual websites work?**<br>
Yes. Byway runs on the same engine as Microsoft Edge, which is closely related to Chrome's. If a page
looks wrong, click the shield and turn blocking off for that site.

**Do I have to give up my old browser?**<br>
No. Setup copies your things and leaves the originals where they are. Keep both for as long as you like.

**Does Byway collect anything about me?**<br>
No. There's no account, and your history, bookmarks and passwords are kept on your PC. Byway goes
online to fetch its blocking lists, to look for a new version here on GitHub, and for features you use, such as search suggestions
(DuckDuckGo, unless you pick another) and translation (Google). The Microsoft engine underneath
follows your Windows privacy settings.

**How do I update it?**<br>
Byway looks here for a new version once a day and asks before it downloads anything. Click **Install
and restart** and your tabs come back. You can switch the daily check off in Settings.

Still on version 0.1.0? That one can't update itself: close Byway, download the newest version here and
run **Install Byway** again. Everything you saved stays, and it's the last time you need to.

**How do I remove it?**<br>
Close Byway and open the extracted folder. Click the address bar at the top of the folder window, type `powershell` and press Enter. Then paste this:

```powershell
powershell -ExecutionPolicy Bypass -File install.ps1 -Uninstall
```

Your saved data stays in `%LOCALAPPDATA%\LiteBrowser` until you delete that folder.

**Is there a Mac or phone version?**<br>
Not here. Byway is for Windows 10 and 11 (64-bit).

**Something isn't right!**<br>
Byway is young, and hearing about bumps in the road helps. [Tell us what happened](https://github.com/fitzy453/BywayBrowser/issues).

## How we measured

We ran both tests in December 2026 on one Windows 11 PC with 32 GB of memory, using the same Byway you
can download here.

**Ads and trackers.** We opened each site's front page twice in a fresh copy of Byway and wrote down
the number on its shield. The chart shows the average. Sites change their ads all the time, so
you'll see different numbers.

**Memory.** Each browser started fresh and opened the same ten simple test pages. We added up the
figure Task Manager shows as "Memory" for all of its processes, about 30, 90 and 150 seconds in,
and averaged it. Byway, Chrome and Edge ran twice and Brave once.

Much of Byway's lead comes from handing memory it isn't using back to Windows. The total each
browser had set aside was much closer: about 614 MB for Byway, 634 for Brave, 663 for Chrome and
692 for Edge. Busy websites use far more than our test pages did, so your numbers will differ.

<sub>Byway uses open-source work by others. Their licences are in `THIRD_PARTY_NOTICES.md` inside the download, together with the changed source of the ad-blocking library. Chrome, Edge, Brave and Windows are trademarks of their owners, who have nothing to do with Byway.</sub>

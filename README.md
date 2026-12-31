# Spotify AI Music Blocker
[![License: MIT](https://img.shields.io/github/license/CennoxX/spotify-ai-blocker)](LICENSE)
[![Greasy Fork version](https://img.shields.io/greasyfork/v/546762)](https://greasyfork.org/en/scripts/546762)
[![AI artists](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FCennoxX%2Fspotify-ai-blocker%2Fmain%2F.github%2Fbadges%2Fartists.json)](SpotifyAiArtists.csv)

**Block AI-generated music on Spotify**

Automatically blocks artists known for AI-generated music using a community-maintained list.
- Runs directly in your browser
- No manual blocking
- Daily updated
- Fully open source

## Check if a Spotify Artist is AI-Generated
Wondering if a Spotify artist is AI-generated? If you don’t want to install the script and just want to check an artist, you can search the list of AI music artists here:  
**[Search the AI Artist List](https://github.com/CennoxX/spotify-ai-blocker/blob/main/SpotifyAiArtists.csv)**

Use the **Search this file** box at the top of the page to look for the artist name or ID.

## Installation
1. Install a userscript manager:
   - The script requires direct page-context access to hook Spotify's internal requests. Depending on the userscript manager, additional configuration may be required.
   - **[Tampermonkey](https://www.tampermonkey.net/index.php)**
     - If you use Chrome, you must allow Tampermonkey to run scripts: [Permission to execute userscripts](https://www.tampermonkey.net/faq.php#Q209).
   - **[Violentmonkey](https://violentmonkey.github.io/)**
     - If you use Firefox, enable **Bypass CSP in Firefox** in Violentmonkey's settings.
2. Open the script on:
   - **[GreasyFork](https://greasyfork.org/scripts/546762-spotify-ai-artist-blocker)**
   - **[GitHub](https://github.com/CennoxX/spotify-ai-blocker/raw/refs/heads/main/SpotifyAiBlocker.user.js)**
3. Click **Install** and confirm.
4. Open **[Spotify Web Player](https://open.spotify.com/)** to run the script.

## How It Works
The script automatically blocks artists from a community list of AI-generated music and runs quietly when you open Spotify Web.

> [!CAUTION]
> Spotify does not provide an official API for blocking artists. This userscript mimics requests made by Spotify’s web player and may violate Spotify's Terms of Service. Use at your own risk.

1. **List Fetching:** Daily loads a crowd-sourced CSV list of artists generating AI music from GitHub.
2. **Token Capture:** Hooks into Spotify’s internal `fetch` requests to extract the access token.
3. **Username Detection:** Retrieves the logged-in username from Spotify’s `localStorage`.
4. **Blocking:** Sends POST requests with access token and username to Spotify’s private API to block each artist.
5. **Persistence:** Remembers blocked artists and last run date using `localStorage` to prevent duplicate requests.

## Help Improve the List
Found an AI-generated artist that is not on the list? Submit them using the [GitHub submission form](https://github.com/CennoxX/spotify-ai-blocker/issues/new?template=ai-artist.yml).

You can also submit the currently playing or the currently opened artist anonymously from Spotify Web: Hold **Shift + Right Click** (Spotify disables the normal context menu), then go to **Tampermonkey → Spotify AI Artist Blocker → Report playing AI Artist / Report opened AI Artist**. A new submission with the artist will automatically be created.

## Data Sources
Spotify AI Music Blocker combines community submissions with artists imported from other lists.
- [loved.music AI Artists](https://github.com/gounetmusic/loved-music-ai-artists) – [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), credit loved.music with a link to https://loved.music
- [Zoundhub](https://github.com/xoundbyte/zoundhub) (formerly [Soul Over AI](https://github.com/xoundbyte/soul-over-ai) – [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
- [Spotify AI Blocklist](https://github.com/eye-wave/spotify-ai-blocklist) – GPL-3.0
- [SlopTracker](https://sloptracker.org)
- [Spotify Slop List](https://github.com/TheMrMilchmann/spotify-slop-list)
- [Cevval YouTube AI Blocklist](https://github.com/cevvalkoala/CevvalYoutubeAIBlocklist) – Unlicense

Submissions are checked with the [SubmitHub AI Song Checker](https://www.submithub.com/ai-song-checker).

## Projects Using This List
These projects use [SpotifyAiArtists.csv](SpotifyAiArtists.csv) as a data source.

**Spotify**
- [Spotify AI Blocker Extension](https://github.com/trevonerd/spotify-ai-blocker-extension) – Chrome extension to block AI artists
- [PurePlay](https://github.com/AsTheSeaRises/PurePlay) – Chrome extension to block AI artists
- [Songify](https://github.com/songify-rocks/Songify) – Current-song tool for streamers with artist blocklist import
- [Rustify (PabloSoage)](https://github.com/PabloSoage/Rustify) – Cross-platform music player for your Spotify library
- [Rustify (vtvz)](https://github.com/vtvz/rustify) – Telegram bot to skip AI music on Spotify
- [ShadeTube](https://github.com/shadesofdeath/ShadeTube) – Windows player for your Spotify library
- [Marble](https://github.com/jinbao4/Marble) – Spotify client written in Rust
- [Playlist Manager](https://github.com/JochemKuipers/playlists-manager-app) – Spicetify app to manage playlists
- [fav-songs-py](https://github.com/nikkolaka/fav-songs-py) – Builds playlists from the songs you listen to
- [Spotify AI Blocklist](https://github.com/eye-wave/spotify-ai-blocklist) – AI blocklist for Spicetify

**YouTube Music**
- [Flow AIlist](https://github.com/Flow-Tube/AIlist) – AI music list for YouTube Music, used by [Flow](https://github.com/Flow-Tube/Flow), [Flow Desktop](https://github.com/Flow-Tube/Flow-Desktop) and [Zenith Player](https://github.com/tonieninja/zenith-player)
- [YTM AI Artist Song Blocker](https://github.com/firemountainpeak-lang/YTM-AI-Artist-Song-Blocker) – Chrome extension to block AI artists
- [Nibblez](https://github.com/iGerman00/Nibblez) – iOS tweak to block AI artists by name
- [Depurate](https://github.com/RabehX/Depurate) – Cleans up the YouTube apps on rooted Android
- [Morphe Patches (OrangeTree)](https://github.com/OrangeTree-Dev/Morphe-Patches) – Android patch to tag AI artists
- [Deviload](https://github.com/Pronexsteam/deviload) – Desktop app for music and video
- [Dial](https://github.com/shteeeb/Dial) – Music client focused on the Speed Dial feature
- [ChordPlay](https://github.com/code4nigel/ChordPlay) – Android client
- [YouPlay](https://github.com/Sayan201/YouPlay) – Android client
- [Lily](https://github.com/Visxoz/lily) – Windows client, also for [iOS](https://github.com/Visxoz/Lily-ios)
- [SoundLibert](https://github.com/VasilKotik/SoundLibert) – Windows player

**Multiple platforms**
- [Trackhop](https://github.com/xlollx/Trackhop) – Playlist sync between streaming services
- [Ink Music](https://github.com/inkappdev/ink-music) – Music player for Android, Mac, Windows and Linux
- [YumaPlayer](https://github.com/MuwMx/YumaPlayer) – Android music client for Spotify and YouTube Music
- [Ammit](https://github.com/CappyT/ammit) – AI music blocklist for YouTube Music and Spotify
- [Is There AI In My Playlist?](https://github.com/Oliverrex14/isthereaiinmyplaylist) – Web app to scan playlists for AI music
- [Anti-AI Tunes](https://github.com/joaocarmo/anti-ai-tunes) – Mac menu bar app to skip AI artists in Apple Music
- [Real Stuff](https://github.com/Resilabs/real-stuff) – Browser extension to hide AI content

## FAQ
**Does this work in the Spotify app?**  
Blocking the artists only works in the Spotify Web Player. But once blocked, the artists are blocked everywhere you use Spotify.

**Do I need to install this on every device?**  
No, the block applies globally to your Spotify account, so once an artist is blocked, it counts on all devices.

**Can I unblock artists later?**  
Yes, just unblock them on their artist page, they will not be blocked from that device again.

**Will this get my Spotify account banned?**  
No known bans so far, but it uses unofficial methods and could theoretically violate ToS.

## Support
Other problems? Open an [issue on GitHub](https://github.com/CennoxX/spotify-ai-blocker/issues/new).

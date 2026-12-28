<div align="center">

<a href="https://cavehub.top"><img src="./media/cave-room.webp" width="100%" alt="The Cave Room: friends sitting around a fire inside a cave lit by torches, crystals and string lights, under the word Cave"></a>

### Movies, shows, anime, live TV, manga and music. One app, watched together.

Cave plays what you love in a native player, tells you what to watch first,<br/>and seats your friends around the same fire while you watch.

[![Website](https://img.shields.io/badge/cavehub.top-visit-E8883A?style=for-the-badge&labelColor=1a1a1a)](https://cavehub.top) &nbsp; ![Version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fcavehub.top%2Fthemes%2Fapi%2Fupdates%2Fv1%2Flatest&query=%24.stable&label=version&color=E8883A&style=for-the-badge&labelColor=1a1a1a) &nbsp; ![Access](https://img.shields.io/badge/access-invite%20only-D9A441?style=for-the-badge&labelColor=1a1a1a)

</div>

## Pick up where you left off

<img src="./media/cave-home.jpg" width="100%" alt="Cave's home screen: a Continue Watching row above a full-width trailer of one of today's top titles">

Continue Watching sits on top, with today's biggest titles playing behind it. A native **libmpv** player handles HDR, dual subtitles and intro skipping, and a **Rust** engine drops the fake streams and ranks the rest by quality.

## Know what to watch first

<img src="./media/universe-map.webp" width="100%" alt="A map of Marvel titles joined by arrows that all lead to Avengers: Doomsday, with five films already watched and the next one marked Start here">

Open a title from a big universe and Cave draws the road to it: what you have seen, what is missing, how many hours are left and where to start. Marvel, Dragon Ball, Star Wars and 16 more are mapped by hand. Other film and anime series get a map of their own automatically.

## See your month in crystals

<img src="./media/recap.webp" width="100%" alt="A monthly recap page: 59 hours watched, shown as a ring of glowing blue crystals, one for each day">

Every member has a page on [cavehub.top](https://cavehub.top) with levels, badges and a 3D recap. Each crystal is a day, and the taller it stands, the more you watched. What you share is up to you.

<sub>The recap and the Cave Room above show sample members.</sub>

## Everything else in the cave

- **Watch together.** Synced playback, chat, drawing on the video, and a seat in the Cave Room for up to 15 people.
- **Live TV.** Your own playlists with a full guide, catch-up, recording, and up to four channels at once.
- **Read and listen.** Manga, eBooks and music, each with its own room.
- **Stay in touch.** Friends, messages, and a Discord status that shows only what you allow.
- **Bring your services.** Trakt, Simkl, MyAnimeList, AniList, Plex, Jellyfin and Emby.
- **Make it yours.** Ready-made looks, a theme studio, and 16 languages, including Arabic with a true right-to-left layout.

## Where it runs

| Device | Status |
|---|---|
| **Windows** | Available, and updates itself in the background |
| **Android phones** | Available |
| **Android TV** | Available, for 64-bit and 32-bit devices |
| **LG and Samsung TVs** | Experimental: webOS 22 or Tizen 7 and newer |
| **macOS and Linux** | Supported in the code, with no package in the current release |

## How it is built

| Project | What it does | Made with |
|---|---|---|
| **Cave Desktop** | The app, on every device above | Tauri 2, React, TypeScript, Rust, libmpv |
| **Cave API** | Accounts, sync, profiles and updates | NestJS, PostgreSQL |
| **Cave Website** | Profiles, recaps, badges and the leaderboard | Next.js |
| **Cave Actions** | Builds and release tooling | GitHub Actions |

These repositories are private for now.

## Get Cave

Cave is free and **invite-only**. Members install it once, sign in with their Cave account, and get new versions from there. To see who is already inside, visit [cavehub.top](https://cavehub.top).

> [!IMPORTANT]
> Cave is a media player and a client for the open Stremio addon protocol. It hosts, indexes and ships no media, and it bundles no content addons. Use it with your own media and sources you are authorized to access. Cave is not affiliated with or endorsed by Stremio, and it uses Trakt but is not endorsed or certified by Trakt.

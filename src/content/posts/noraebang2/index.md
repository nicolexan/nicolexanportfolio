---
title: Noraebang - UX Improvements and Android App
published: 2026-12-11
description: "Describing more things that I've done to improve the application."
image: "architecture.png"
tags: ["Project", "AWS", "UX"]
category: Cloud Projects
draft: false
---

> Unfortunately, this project isn't public. However, if you know me personally, I would be open to adding you as a test user! Talk to me in person if you're interested. You can check out our landing page here:  [Noraebang Landing Page](https://noraebang.nicolexan.com/)


The exact changes are recorded in the `CHANGELOG` section of this post, but I wanted to explain exactly what I did and why I did.

## Web Application
### The Library
I love the library. There's a pinned albums/playlists on the top and then you can see *all* of your songs below it:
![The Library](library.png)

### Navigation & Customization Bar
For the navigation, I wanted to keep it really simple so I have buttons for the different pages: Library, Albums, Playlists, and Upload
And then I have some icons for customization:
![Navigation Bar](navi.png)
- The first is Edit Mode, when selected, you can edit the metadata of any song or album to correct mistakes or even override ugly covers if you really wanted to.
![Edit Mode](editmode.png)
- The second is an accent color picker, I prefer blue, but I wanted to give the option to switch things up. I don't have a ton of places where the accent color is because I wanted to keep a seamless look. But! The option is there.
- Dark Mode and Light Mode toggle. Enough said haha.
- Profile icon, this is synced with your Google profile picture, if you don't have a picture it'll show the grayed out one.
- Sign out, if you wanted to.

### Filtering
On each page, you'll see something similar, there are genre chips to sort out the music by genre, a search bar to search for something specific, and a filter button to sort by artist, album, etc:
![filter](filter.png)

### Queued and Recently Played
You can open up the queue to see what's next, and you can also skip to a particular song in the queue or remove it. The last 30 songs you played will be shown in the `Recently Played`:
![queue and recently played side tab](queue.png)

### Quickly Add a Song to Multiple Playlists
In the library tab, you can click the `+` beside the song to add it to as many playlists as you want:
![adding songs to playlists](add.png)

### Albums
The album page is pretty similar to the library, it has a pinned section just for the pinned albums, and the only change is changing the view. The below image shows the list view:
![albums](albums.png)
This is the grid view:
![albums in grid view](albumgrid.png)

### Playlists
You can create and customization playlists with cover photos, descriptions, and clever titles. It also has the different views and a search. This page also allows you to drag the albums in whatever order you want.
![playlists](playlists.png)

Creating a playlist is **SO** easy. You set a title and a description and then it brings up this page where you can bulk select to add songs:
![create playlist page](createplay.png)

![Music player](player.png)

### The Music Player
The music player is unchanging on a majority of the pages. There's a shuffle toggle, a loop button, the queue button, a volume switch, and my favorite: the Now Playing page.
![Music player](player.png)

### The Now Playing Page
You get a really aesthetic view here:
![The Now Playing Page](nowplaying.png)

### Android App
The Android App is really similar, just a few minor adjustments. I've replaced the Upload tab with a Cloud tab where you can manage offline downloads and still have the upload box:
![Some pages from the android app](android.png)

And I had made landscape Now Playing tab, mostly for aesthetics purposes, for these Now Playing pages, you can swipe or tap the vinyl to affect the music:
![android landscape now playing](android2.png)

## CHANGELOG
### Web Application
- Album pages: a spinning-vinyl header, pin, play/shuffle, add the whole album to a playlist
- Drag to reorder songs in a playlist, and drag to arrange playlists themselves, with pinned ones kept on top
- Bulk add: the ＋ picker works as a checklist, and playlists have an "Add songs" side panel with search
- Queue side panel with a "Recently played" tab, synced to your account and capped at 30
- Full-screen Now Playing with a turntable: the record spins, the tonearm drops, and the light glows
- Volume slider, repeat (off / list / one song), previous / next / shuffle
- Scrolling titles for long song names
- In-app editing in edit mode
    - song and album details, written into the MP3 tags
    - album covers
    - saves in the background with a "Saving x/y" pill
- Customization: accent colour slider, light/dark toggle
- Albums and Playlists pages
    - pinned on top, then search and genre chips
    - grid or list view, with ▶ play in the list
    - five covers across
    - a funnel sort button
- New favicon (white logo in dark mode, black in light)

### Android App
- Wrapped the web app. App icon and splash screen from the logo
- Google sign-in through the system browser, returning via `noraebang://callback`
- Background playback: lock-screen and notification controls, keeps playing with the screen off and between songs
- Phone layout
    - bottom tab bar, mini player, customize menu
    - no page titles
    - edge-to-edge screen with safe-area padding
    - centred covers
- Landscape Now Playing: tilted cover beside the turntable. Swipe to skip and tap to pause, in both orientations
- Offline downloads per album or playlist
    - cloud → ⬇ button
    - songs and cover art saved on the phone
    - library still works offline
- Cloud tab: what's on the phone and how much space it takes, plus uploading

### Backend / infra
- New API routes: 
    - The API Lambda now includes the tag library, with more memory and a longer timeout
    - `PATCH /tracks/{id}` rewrites tags in S3
    - `POST /albums/art`
    - `GET/POST /recent`
    - `PUT /playlists/order`

### Testing
- Backend tests: `35 → 63`

## The Process
## To-Do
**Android App**
1. Native playback: Media3 `MediaLibraryService` + ExoPlayer, controlled from the app through a small
     Capacitor plugin (`player.svelte.ts` gets a web `<audio>` backend and a native one). Replaces the
     media-session plugin + wake-lock workaround; also the base for downloads
2. Android Auto: hand the sign-in tokens to native (stored securely, refreshed there), a browse tree
     (Recently played · Playlists · Albums · Library), stream links fetched as songs play, manifest
     entries + a small monochrome car icon
3. Test with the Desktop Head Unit (Android SDK), then in the car (Android Auto developer mode →
     "Unknown sources", since the app is sideloaded). Later: "Hey Google, play … on noraebang".
4. Build a signed APK and install it with `adb`

:::note[Reflection]
The night before, as I was finishing the rate limiting, I had fleshed out the entire premise for what I wanted to make: a fully customizable personal music streaming library. And within 12 hours I do have a somewhat functional web application! It doesn't have everything I want just yet, but today has been fueled with motivation to get it going. Now the only caveat is that I need to find somewhere to purchase my obscure German pop music...
:::

::github{repo="nicolexan/noraebang"}

::github{repo="nicolexan/Cloud"}

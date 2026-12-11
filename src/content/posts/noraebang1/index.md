---
title: Noraebang - Personal Music Streaming Library
published: 2026-12-09
description: "I had a bone to pick with Spotify and I wanted to own my music while supporting the artists directly."
image: "architecture.png"
tags: ["Project", "AWS", "GCP"]
category: Cloud Projects
draft: false
---

> Unfortunately, this project isn't public. However, if you know me personally, I would be open to adding you as a test user! Talk to me in person if you're interested.

## The Why?
To be honest, I'm trying to be more frugal; yet I'm probably still going to be spending the same amount of money per month because I'll be purchasing a lot of music to make up for the lack of a subscription. I want to support the artists I like directly by purchasing their music. I also wanted to have a space that was less algorithm curated? Though I wonder how I will discover new music, that's something that Spotify was quite good at. I don't really love Spotify's method of paying creators, I think it's drastically different than a video streaming service like Disney since Disney produces most of what's hosted on it, so everything goes back to the employees or the cloud costs. Though for Spotify, a lot of it goes to the people who didn't make the music. I think Spotify does a lot of great things by making new music and new artists discoverable to people using their subscription. Anyhow, I'm rambling quite a bit about this. As you can see, this is the first cloud project that I'll be using personally in my day to day; so I'm quite excited.

## The Process
### Google OAuth
I started by feeding my thoughts to claude, about a page or two worth of notes concocted from my own neurons. I knew I wanted to manage the login process with Google's OAuth which would lessen the security load on my end and allow me to whitelist specific email addresses. I've only used GCP a handful of times for my engineering projects in school so AI walked me through how to set that up:

![Setting up OAuth](./googleoauthconfig.png)

### The Landing Page
Originally it started with a placeholder once I figured out the API for the login and making sure it rejects non-whitelisted emails:
![The beginning of the landing page](./placeholderpage.png)
And then, because this project is going to be private, for me and maybe a few friends, there wasn't really anyway to showcase the site without logging in so I created the landing page to describe the project for visitors.
![The landing page](./landingpage.png)

### Uploading Music with AWS CLI
Just for testing purposes I simply used AWS CLI from my local machine to upload my MP3s. (*Though I will be honest, these were converted files since they were just cover songs.*) Once I could do that, I moved on to making a user's homescreen:
![The first player interation](./initialplayer.png)
There isn't too much to see because it was just for testing out the syncing with the S3 bucket, which worked nicely!

### Customization and Playlists
Playlists are a big reason why I loved Spotify, so I wanted to be able to customize playlists how I wanted with a description, cover, and title:
![A playlist I made of Emma Nissen's covers](./customplaylists.png)
As you can probably tell, I really like Emma Nissen. (*She's a Christian Jazz singer, and she's really talented, I highly recommend.*) And here is the library view with a pinned playlist:
![The library](./librarypage.png)

### Styling
I also wanted to get a consistent style down so I feed it some UI images that I though matched the vibe of what I wanted. Something I wanted to differentiate my app was add the little vinyl motion when hovering over the playlist, I thought it was a really nice touch.

And then I pulled a font I found on a Korean website (*it was free use, fyi*) which would pair with the noraebang name nicely. 

:::note[Translation]
노래방 or noraebang is the Korean word to describe a Karaoke place or quite literally a *song room*, I couldn't think of anything else at the time of coming up with a name!
:::

### Updated Upload Process
The last item on my to-do for this week is to add an upload feature, that way I won't have to use the AWS CLI everytime. I added a new route in the API for `POST /uploads` and returns a 1-hour signed upload link for each MP3 into my user's folder. There's a new upload tab in the header and I can keep navigating the web application while uploads are queueing.
![The upload page](./upload.png)
![The library](./library2.png)



## The Infrastructure & Backend
`noraebang.nicolexan.com` runs on a private S3 bucket behind CloudFront with HTTPS, all managed by Terraform. It uses my existing DNS zone `nicolexan.com` and deploys through GitHub Actions. The signin is managed with Google login through Cognito at `auth.noraebang.nicolexan.com`. An allowlist Lambda rejects anyone not listed, and the emails live only in a GitHub secret. I stay signed in for 30 days. For storing the music, I'm using a versioned S3 bucket with a separate folder per user. I can upload an MP3 and a Lambda reads its tags and cover art into DynamoDB within seconds. The API uses `api.noraebang.nicolexan.com`, with every route behind sign-in and each user limited to their own data. It covers tracks, short-lived stream links, playlists and cover uploads.

## The Frontend
A public landing page for sharing the project on my portfolio complete with the 상상토끼 header font, light and dark mode, and the light-blue accent. The library itself has search, genre chips, sorting, and a pinned-playlist shelf. Then there's also playlists with names, descriptions and custom covers, which I can pin, edit and delete. Songs are added with ＋ and removed with －. And I wanted an always-visible player bar: seeking, shuffle that keeps the current song, play/pause on playlists, and lock-screen and headphone controls, which are quite handy.

## Testing
35 backend tests run before every infrastructure deploy, and the web app is type-checked before every deploy.

## To-Do
**Web App**
- Drag to reorder songs in a playlist.
- A "Queue" view and a full-screen Now Playing page (like the left half of your inspiration image).
- Bulk-select songs to add to a playlist.
- Editing a song's genre or title in the app, instead of re-tagging the file.
- Alnum view page

**Android App**
- Setup: install Android Studio and JDK 21, and wrap the existing app with Capacitor.
- Sign-in on the phone: sign in through the system browser and return to the app through a noraebang://callback link. Cognito and CORS already allow this.
- Background playback: a native media plugin so music keeps playing with the screen off, with lock-screen controls. This is the main risk, so I'd test it first.
- Offline listening: a download toggle per playlist or song, playing from the local file when one exists. A Storage screen would show the space used, with "remove" and "remove all" to go back to streaming.
- Install: build a signed APK and install it with adb; no Play Store needed.

:::note[Reflection]
The night before, as I was finishing the rate limiting, I had fleshed out the entire premise for what I wanted to make: a fully customizable personal music streaming library. And within 12 hours I do have a somewhat functional web application! It doesn't have everything I want just yet, but today has been fueled with motivation to get it going. Now the only caveat is that I need to find somewhere to purchase my obscure German pop music...
:::

::github{repo="nicolexan/noraebang"}

::github{repo="nicolexan/Cloud"}

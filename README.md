<p align="center">
  <img src="media/icon.png" width="128" alt="ritsu! app icon">
</p>

<p align="center">
  <a href="https://bsky.app/profile/ritsuapp.bsky.social">
    <img src="https://img.shields.io/badge/Bluesky-@ritsuapp.bsky.social-0285FF?style=flat&logo=bluesky&logoColor=white" alt="Bluesky" />
  </a>
</p>

# ritsu!

A companion app for osu! players. ritsu! shows your stats, top plays, rank
history and friends in one place on your phone. Official updates on [BlueSky](https://bsky.app/profile/ritsuapp.bsky.social).

## join the iOS beta

ritsu! is in public beta on TestFlight.

1. Install [TestFlight](https://apps.apple.com/app/testflight/id899247664) on your iPhone.
2. Open the [beta link](https://testflight.apple.com/join/UsvCNMp7).
3. Tap **Accept**, then **Install**.

Requirements: an iPhone on iOS 15 or later. iPad is not supported yet.
Beta spots are limited; if the link says the beta is full, check back later
or watch this repository for updates.

## features the app currently has

- **Home:** pp, global and country rank, accuracy, play count, at a glance.
- **Stats:** rank and pp history (via [osu!track](https://ameobea.me/osutrack/)), grade counts, mods in your top plays.
- **Plays:** your top and recent plays.
- **Maps:** open a map you've played before for its difficulty stats and the song on Spotify (Check TestFlight Feedback resolution status for the multi-platform search [here.](https://github.com/samvictordr/ritsu/issues/1))
- **Customizable themes:** customizable three tone themes
- All four modes: osu!, taiko, catch and mania.

You sign in with your osu! account on osu! web. ritsu! never really sees
your password its just a osu! connector per se

## report bugs or suggest something

- **Bugs:** [open a bug report](../../issues/new?template=bug_report.yml).
- **Ideas:** [open a feature request](../../issues/new?template=feature_request.yml).
- **Quick questions and chat (if you wanna get in direct touch w me):** (invite coming soon). 

you can also send feedback from inside TestFlight ofc: take a screenshot while
using ritsu! and tap **Share Beta Feedback**.

also, make sure if you're opening an issue, that issue hasn't been opened before (or similar ones)

## here's a quick demo if you wanna see (this is build 3.1.0-1 public beta, outdated demo, will replace)



https://github.com/user-attachments/assets/21efa22c-9e68-4839-8c39-7a5800bb601c


what's new with 3.1.0-5:
- Settings is now it's own page, access it using the gear icon in the Me page, 
- A new "about ritsu!" page, where you can check what version you're on and also check the offical ritsu! X account (probably will use this for announcements of major features. I might pivot to using Bluesky instead, but X for now)
- ritsu! now supports themes and customizations! A few color combos have been added for now :)
- Star rating pills now use osu!'s own offcial difficulty colours (thank you for the feedback!)
- Peak ranking bug fixed (thanks XAER!!)
- Recent plays now show how long ago each was play was played.

## features in pipeline
> [!NOTE]
> check the issues for status of TestFlight Feedbacks, I keep updating them as I get feedback from the public beta testers.
- [ ] Widget Support (choices bw pp, Global Rank, ii, or country rank) - Home screen (+ lock screen for iOS)
- [ ] Compatibility for iPad & iPhone Duo (lacking dedicated testers. if you are interested, dm the official ritsu! bluesky: @ritsuapp.bsky.social)
- [x] Customizable accents for app theming
- [ ] Android release (public beta)
- [ ] play-style and improvement analysis (ferry ii)
- [ ] enhanced visuals for past play analysis
- [ ] Mutualify feature parity
- [ ] Light and dark mode toggles
- [ ] Beatmap look up
- [ ] User look up


## Privacy

Read the [privacy policy](https://github.com/samvictordr/ritsu-docs/blob/main/PRIVACY_POLICY.md).
basically no ads, no analytics, no tracking, except for Sentry which we use for error mitigation and nothing else. sentry collects strictly non-personal stuff and data is stored under EU regulations regardless.

## FAQs:
<details>
<summary>Why use it over the osu! website? </summary>
<br>
Phone-first, the Spotify song lookup, osu!track history in one place, and widgets coming in 3.2 (Homescreen widgets, and lockscreen as well)
</details>

<details>
<summary>Why do I have to log in?</summary>
<br>
you have to sign in so the app can pull your stats from osu!. your stats are kept on your phone and the only thing on ritsu!'s server is what friends needs (your osu! id, username and friend code). full details in the privacy policy. A username-only sign in is on the feature pipeline as well
</details>


<details>
<summary>Is it or will it be open source?</summary>
<br>
Not for now no. It's planned, soon.
</details>

<details>
<summary>is there an Android build?</summary>
<br>
Planned, after iOS is stable and in production. but rest assured, there definitely will be a Android build. When it does drop, it will show only in the readme here as a beta link and is likely to be announced only on the official ritsu! bluesky. 
</details>

<details>
<summary>will ritsu! ever become paid/have in app subscriptions? </summary>
<br>
Nope & nope.
</details>

<br/>

> [!NOTE]
> ritsu! is an independent, free fan project. It is not affiliated with, endorsed by, or sponsored by ppy Pty Ltd. "osu!" is a trademark of ppy Pty Ltd.

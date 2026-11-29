# Sakura's Streaming: Features

Movies, TV shows and anime in one app — for Windows, Linux, Android phones/tablets and Android TV.
No account is needed to use any of it.

## Everything in One Place
- Films, series and anime in a single catalogue instead of three apps
- The same app and the same features on desktop, phone and TV
- One file to install: pick the universal build, or a smaller one made for your device
- Remembers where you were and what you were watching

## Finding Something to Watch
- Home shelves: **Continue Watching, Trending, Popular, Newest, Anime TV, Anime Movies, TV Shows, Movies**
- Switch the whole page with the **scope pills** (All / Anime TV / Anime Movies / TV Shows / Movies)
- **Filters** for genre, type, year and sorting
- **Search** that starts when you pause typing, with the same filters applied to the results
- **Voice search** on Android phones and TVs that support it
- **Genres** tab for browsing by category
- **Schedule** tab showing what airs each day, with a Today shortcut
- Posters fill in immediately, and there is a **Find poster** option when art is missing
- A **Reload** button on any title page fetches fresh details
- Your shelves appear instantly on the next launch, then update quietly in the background

## Watching
- Streams play **directly inside the app** — no external player, no browser
- **Hardware decoding** on by default for smooth 1080p, with an off switch if a device paints a
  blank or solid-colour picture
- **Default Quality**: 1080, 720, 480 or **Auto**. Auto takes the best version the stream offers,
  and choosing a height is actually respected
- Streams are picked so a **silent video-only version is never chosen** when one with sound exists
- **Resume** where you left off, per episode, saved as you watch
- **Auto-play next episode**, plus previous/next buttons
- **Skip Intro** and **Skip Outro** buttons, with optional automatic intro skipping
- **SUB / DUB switch** on anime, which reloads the matching version cleanly
- **Subtitle toggle** and **audio track selection**
- **Switch source** any time from the player: every server that answered is listed with its quality
  and language
- **±15 seconds** seeking from a remote, and holding the button seeks faster
- **Fullscreen** with F, F11 or the on-screen button, and Esc to leave
- A live **download-speed meter** shows how the stream is keeping up
- Buffering and startup share one clear indicator, so a press never gets wasted
- A **SAK error code** appears on a failed title so support can identify the cause

## When a Provider Misbehaves
Some sites insist on playing in their own page. Sakura opens that page **inside the app**, never in
your browser, and keeps it clean:
- **Ad redirects are blocked** — the page cannot send you off to an ad site
- **Pop-ups are disabled** before the page's own scripts run, and common ad frames are hidden
- Playback **starts automatically** and unmutes as soon as the picture appears
- You can **switch providers** from the player banner without leaving the screen
- When an episode ends, the app knows, so a series can move on
- The provider that worked is remembered and tried first next time

## Sources That Keep Working
- Many playback providers built in, including anime and movie/TV sources
- Choose your **main source**, switch the others on or off, and set their priority
- If one fails, the app **tries the next automatically** — up to 4 attempts per episode
- A source that keeps failing is **set aside for a while**, so it cannot slow down every request
- Android needs no companion server; the phone or TV box works on its own

## Profiles
- Up to **6 profiles**, each with its own name, picture, colour, history, saved list and playback settings
- **"Who's watching?"** picker when more than one profile exists
- Switch profiles at any time from the avatar in the top bar
- Add, edit or delete profiles from one place

## Kids Mode and Parental Controls
- **Kids profiles** limited to an age: 7, 10, 13, 14 or 16, and never adult titles
- **Block any genre** per profile; the strongest categories are always blocked and cannot be unlocked
- Blocked genres also disappear from Home, Genres and filters
- **Daily screen-time limit** from 30 minutes to 4 hours, with a warning 5 minutes before the end
- **Bedtime window** that can cross midnight
- **Parental PIN** of 4–6 digits, stored hashed, with a lockout after repeated wrong guesses
- **Give more time** from the lock screen: +15 min, +30 min, +1 hour, or skip bedtime tonight
- Titles without a trusted age rating stay hidden unless marked as family viewing and you allow it
- Kids see **Home and Genres only** — no Schedule and no Settings

## My List, Folders and Continue Watching
- **My list** button on every title, newest first, up to 200 titles
- **Custom folders** you create by name, shown next to My List
- **Continue Watching** with a progress bar and time left, up to 20 titles
- An ended episode becomes **Up next**, and a finished series leaves the row
- Remove any card with one press; untouched entries clear themselves after 180 days
- Kids profiles only see saved titles their rules allow

## Optional Account and Sync
- **Guest mode is fully local** — nothing leaves the device
- Optional **Google sign-in** to sync My List, folders, profiles and watch progress between devices
- Playback always works from the device first; a sync problem never stops you watching

## Proxies, Privacy and Regions
- **HTTP/HTTPS proxy** support
- **Tor** support with a configurable port
- Automatically **reuse a VPN or Tor you already run**
- **Country/region** setting for the catalogue, artwork and Tor exit country
- Passwords and tokens are hidden before anything reaches a log

## Built for the Remote
- Made for Android TV: the app appears in the TV launcher with its own banner
- Every card, button and row responds to the **D-pad**, with a clear focus ring
- **Long-press OK** on a card for quick actions
- On-screen **remote keyboard** for search, plus voice search where available
- Subtitles, audio, quality and source controls are all reachable with a few presses
- Left and right seek, centre plays and pauses, and a press while loading shows status instead of
  pausing nothing

## Look and Feel
- A sakura-inspired theme: glass panels, gradient headings, poster hero images
- Petals and ambience settle down when you stop touching the app, so an idle app costs nothing
- Loading shelves use soft shimmer placeholders
- Decorative animation pauses during playback so it can never cost a frame
- Layouts adapt to phone, desktop and TV screens without overflowing

## Languages
English, Русский, Español, Português, Français, Deutsch, 日本語, 한국어, 中文 and 繁體中文.

## Where It Runs
- **Windows 10/11** — the installer includes the runtime; provider pages need Microsoft's free
  WebView2 (already present on Windows 11 and current Windows 10)
- **Linux** — GTK 3, libmpv and WebKitGTK 4.1; install the `.deb` or run the `.tar.gz`
- **Android 7.0 and newer** — phones, tablets and Android TV boxes, including older 32-bit boxes
- The Windows and Linux apps use a small local service for the catalogue; the Android app connects
  to it over your home network, and **Find my PC** finds it automatically

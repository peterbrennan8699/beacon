# Beacon

**Play your own movies and TV shows on any TV, phone or PC in your home. No account and no sign-in.**

Beacon runs on a Windows PC and turns your folders of films and shows into a library you can browse from the sofa. Your files stay where they are, and there is nothing to sign up for.

![Beacon's home screen, with Continue Watching and Recently Added rows](screenshots/home.jpg)

## Download

Get both files from the [latest release](../../releases/latest):

| File | What it's for |
|---|---|
| `Beacon.for.Windows.zip` | The server, for your Windows PC. Start here. |
| `Beacon.for.Android.apk` | The app for Android TV, Google TV, Fire TV, Shield, phones and tablets. It's also inside the ZIP. |

## What it does

- **No login.** Open it on the TV and press play.
- **Works in a web browser** on TVs, phones, tablets and PCs at home.
- **Android app** that finds your PC by itself and can send surround sound to your receiver.
- **Covers, descriptions and backgrounds** are found for you, and you can change a cover you don't like.
- **Continue Watching, Latest Episodes and a Watched button.**
- **Plays awkward files** by converting them as you watch, when a device can't play them directly.
- **Unprotected Blu-ray ISO files and Blu-ray folders** play too.
- **Never changes, moves or deletes your videos.**

## Screenshots

**Your movies, seven to a row on a TV**

![The Movies page, showing rows of covers](screenshots/movies.jpg)

**A film's own page, ready to carry on where you left off**

![A film's page, with Resume, Start over, Mark watched and Change cover buttons](screenshots/film.jpg)

The films shown are open movies from the [Blender Foundation and Blender Studio](https://studio.blender.org/films/), shared under [Creative Commons Attribution](https://creativecommons.org/licenses/by/4.0/) licences. They don't come with Beacon.

## What you need

- A 64-bit Windows 10 or 11 PC that stays on while you watch
- Your own movies and shows, on that PC, a USB drive or a network drive
- For the app: Android 8 or newer

A graphics card helps when Beacon has to convert 4K files. Without one, those may stutter in a browser.

## Setting up

1. Right-click the ZIP and choose **Extract All**. Put the Beacon folder somewhere like Documents, not Program Files.
2. Open **Beacon.exe**. Windows may say **Windows protected your PC**, because Beacon is home-made and isn't signed by a company. If you're happy to run it, choose **More info**, then **Run anyway**.
3. When Windows Firewall asks, allow **Private networks** only.
4. Add your movie and TV folders on the Settings page that opens.
5. On your TV, open the address shown on the Settings page, such as `http://192.168.1.20:8200`.

**To get the Android TV app**, install **Downloader** on the TV and type that same address with `/beacon.apk` on the end.

The full instructions are in the ZIP as a PDF.

## Optional: more covers with your own TMDB key

Beacon finds covers without any key. To search TMDB for a different cover, or fix a title Beacon got wrong, add a key of your own:

1. Create a free account at [themoviedb.org](https://www.themoviedb.org).
2. In your account settings, open **API** and request a key for personal use.
3. Copy the **API Key** (32 letters and numbers) into Beacon's Settings page, on the PC that runs Beacon.

No key comes with Beacon. Yours stays on your PC and is only sent to TMDB. Please don't share it.

## Please know before you install

- **There is no password.** Anyone on your home network can use it. Don't open its port on your router, and don't run it on public or shared Wi-Fi.
- **Everyone shares one library** and one watched list.
- **Copy-protected discs and DVD discs don't play.**
- **Beacon comes with no films or shows**, and doesn't find or download any. Use it with videos you have the right to play.
- It's a home-made project, offered as it is, with no guarantee.

## Privacy

Your file list, settings and what you watch stay on your PC. To find covers and descriptions, Beacon sends titles to TVmaze, Cinemeta and, only if you add your own key, TMDB.

## Support Beacon

Beacon is free. If you enjoy it, a donation is welcome but never expected, and it doesn't unlock anything.

**[Support Beacon on Ko-fi](https://ko-fi.com/beacontv)**

## Problems and ideas

Open an [issue](../../issues) and say what device you're using, what kind of file it is and what you saw on screen. Please leave out anything private, such as your keys or file lists.

## Credits and licences

- Beacon includes [FFmpeg](https://ffmpeg.org) 8.1.2, built by the [Jellyfin project](https://github.com/jellyfin/jellyfin-ffmpeg) and unmodified, under the GNU GPL version 3 or later. Its source code is available from that link.
- The Android app uses AndroidX, Media3, Guava and Kotlin libraries under the Apache License 2.0.
- TV details come from [TVmaze](https://www.tvmaze.com), licensed CC BY-SA 4.0. Movie details come from Cinemeta.
- This product uses the TMDB API but is not endorsed or certified by TMDB.

Copies of the licences are in the ZIP. Beacon isn't connected with any of these projects.

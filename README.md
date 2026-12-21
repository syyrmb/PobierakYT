# PobierakYT - Retro-style yt-dlp GUI
[![scr-Pobierak.png](https://github.com/CelularBat/PobierakYT/blob/main/readme/frontScreen.png)](https://github.com/CelularBat/PobierakYT/blob/main/readme/frontScreen.png)

### Features:
 - Raw and simple style like in the '90s!
 - Utilizes full potential of yt-dlp!
 - Flexible and customizable - you can use quick settings to download with one click OR you can define lists of your own custom settings and save them! 
 - Lightweight and portable, below 4 MB, does not need 100 MB ram and a decade of time to boot, needs NO dependencies too!
 - Capable of executing many tasks at the same time, asynchronously.
 [![scr-Pobierak.png](https://github.com/CelularBat/PobierakYT/blob/main/readme/advScreen.png)](https://github.com/CelularBat/PobierakYT/blob/main/readme/advScreen.png)
 You can define your own commands to use with yt-dlp, output templates and format quality strings.
### Functionality:
PobierakYT offers many advanced yt-dlp functions with just a click of button(s):
 - Downloading piece of video between defined time frames.
 - Downloading only some chapters or all chapters separated into individual files.
 - Manually choosing audio/video quality from the list.
 - Downloading subtitles.

## Requirements
PobierakYT is currently only available for Windows (7/8/8.1/10/11), but Linux support is also planned.
 - You need to have [yt-dlp.exe](https://github.com/yt-dlp/yt-dlp?tab=readme-ov-file#installation).
 - You need to have folder with [FFMPEG]((https://github.com/yt-dlp/FFmpeg-Builds#ffmpeg-static-auto-builds)) binaries for yt-dlp.
 - You need to download one of the JS runtimes and put its binary together with yt-dlp, so that yt-dlp can solve javascript challenges put up by Google: [QuickJS, around 500 KB of size](https://bellard.org/quickjs/binary_releases/?C=N;O=D), [NodeJS, around 40 MB](https://nodejs.org/en/download), [Deno, around 42 MB](https://github.com/denoland/deno/releases), [Bun, around 78 MB](https://github.com/oven-sh/bun/releases), and using it by going to Options tab -> enable Select a Javascript Runtime -> select the JS runtime you downloaded. Note: yt-dlp tries to use Deno by default, if you downloaded Deno, you don't have to set up the parameters in Options tab. If you downloaded Deno and another JS runtime, PobierakYT will bypass the default behavior of using Deno no matter what alternative JS runtime the user may want to use. Instead, it'll be forced to use the JS runtime of your choice set in Options tab.
 - Preferably, a browser with Google account logged in, so higher-res video/audio options can be resolved (you need to set it up by going to Options tab -> enable Import Cookies from a Browser -> select the browser with Google account logged in).  

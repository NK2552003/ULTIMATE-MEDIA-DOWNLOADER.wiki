# 🎬 Ultimate Media Downloader Wiki

**Hey there!** Welcome to the Ultimate Media Downloader (UMD) Wiki! If you've ever wanted to save a YouTube video for offline studying, grab your favorite Spotify playlist for that long bus ride, or download TikToks to share with friends—you're in the right place!

---

## What Even Is This?

Think of UMD as your one-stop shop for downloading media from the internet. Instead of using 10 different sketchy websites with a million ads, you just type one command in your terminal:

```bash
umd "paste-any-url-here"
```

That's literally it. YouTube video? [Y] Spotify song? [Y] Instagram Reel? [Y] TikTok? [Y] Apple Music Songs [Y]

**It supports 100+ websites.** Yes, you read that right—over a hundred!

---

## Quick Overview

| What You Get | What It Means |
|--------------|---------------|
| **One Command** | Just type `umd` and you're good to go |
| **100+ Platforms** | YouTube, Spotify, Instagram, TikTok, SoundCloud, Apple Music, and way more |
| **HD Quality** | Downloads up to 4K/8K video and 320kbps audio |
| **Auto-Organized** | All your downloads go to one neat folder |
| **Works Everywhere** | Mac, Windows, Linux—we got you |
| **Totally Free** | Open source, no hidden costs, no premium BS |

---

## Getting Started (The TL;DR Version)

### Step 1: Make Sure You Have Python
Most computers already have it. Check by opening Terminal (Mac/Linux) or Command Prompt (Windows):
```bash
python3 --version
```
Need Python? Grab it here: [python.org/downloads](https://www.python.org/downloads/)

### Step 2: Install UMD
Copy-paste these commands:

**Mac/Linux:**
```bash
git clone https://github.com/NK2552003/ULTIMATE-MEDIA-DOWNLOADER.git
cd ULTIMATE-MEDIA-DOWNLOADER
./scripts/setup.sh
```

**Windows:**
```batch
git clone https://github.com/NK2552003/ULTIMATE-MEDIA-DOWNLOADER.git
cd ULTIMATE-MEDIA-DOWNLOADER
.\scripts\setup.bat
```

### Step 3: Download Stuff!
```bash
# Download a YouTube video
umd "https://youtube.com/watch?v=dQw4w9WgXcQ"

# Download just the audio (perfect for music!)
umd "https://youtube.com/watch?v=dQw4w9WgXcQ" --audio-only

# Download a whole playlist
umd "https://youtube.com/playlist?list=PLxxxxxxxx"
```

**Pro tip:** Just run `umd` with no arguments for an interactive menu if you don't want to memorize commands!

---

## Wiki Pages

| Page | What's Inside |
|------|---------------|
| **[[Installation]]** | Detailed setup guide for all operating systems |
| **[[Usage Guide]]** | All the commands and options explained |
| **[[Supported Platforms]]** | Full list of websites that work |
| **[[FAQ]]** | Common questions (and answers!) |
| **[[Troubleshooting]]** | Stuck? Check here first |
| **[[Contributing]]** | Want to help make UMD better? |

---

## 🎵 Popular Use Cases

### For Music Lovers 🎧
```bash
# Download a Spotify song (searches YouTube automatically)
umd "https://open.spotify.com/track/xxx"

# Download as MP3 with album art and metadata
umd "URL" --audio-only --format mp3 --embed-metadata --embed-thumbnail
```

### For Video Hoarders 📺
```bash
# Download in 1080p
umd "URL" --quality 1080p

# Download in the best quality possible
umd "URL" --quality best

# Just see what formats are available
umd "URL" --show-formats
```

### For Social Media Addicts 📱
```bash
# Instagram posts/reels
umd "https://instagram.com/reel/xxx"

# TikTok videos
umd "https://tiktok.com/@user/video/xxx"

# Twitter/X videos
umd "https://twitter.com/user/status/xxx"
```

### For the Lazy (Interactive Mode)
```bash
umd
# Then just follow the prompts!
```

---

## Where Do My Downloads Go?

Everything gets saved to:
```
~/Downloads/UltimateDownloader/
```

Files are organized nicely:
```
UltimateDownloader/
├── Song Artist - Song Name.mp3
├── Cool Video Title.mp4
├── Playlist Name/
│   ├── Track 1.mp3
│   ├── Track 2.mp3
│   └── Track 3.mp3
└── ...
```

Want a different folder? Use `--output`:
```bash
umd "URL" --output ~/Desktop/MyMusic
```

---

## The Legal Stuff (Please Read!)

Look, I am not your parent, but here's the deal:

- **DO** download stuff you have the right to (your own content, Creative Commons, etc.)
- **DO** use this for offline viewing of things you've purchased/have access to
- **DO** use this for educational purposes
- **DON'T** pirate copyrighted content
- **DON'T** redistribute downloaded content illegally

**This tool is for personal and educational use.** Be cool, don't break laws, and respect content creators!

---

## Need Help?

- **Got a bug?** [Open an issue](https://github.com/NK2552003/ULTIMATE-MEDIA-DOWNLOADER/issues)
- **Have a feature idea?** [Start a discussion](https://github.com/NK2552003/ULTIMATE-MEDIA-DOWNLOADER/discussions)
- **Want to contribute?** Check out our [Contributing Guide](https://github.com/NK2552003/ULTIMATE-MEDIA-DOWNLOADER/blob/main/CONTRIBUTING.md)

---

## Show Some Love

If UMD saved you time or made your life easier, consider:
- **Starring the repo** - It helps others find us!
- **Reporting bugs** - Help us squash 'em
- **Contributing code** - PRs are welcome!
- **Telling your friends** - Sharing is caring

---

## 🔧 Built With

UMD stands on the shoulders of giants:
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) - The powerhouse behind media extraction
- [Rich](https://github.com/Textualize/rich) - Makes the terminal look pretty
- [FFmpeg](https://ffmpeg.org/) - Handles all the audio/video magic
- [SpotDL](https://github.com/spotDL/spotify-downloader) - Spotify integration

---

<div align="center">

**Made with ❤️ by [NK2552003](https://github.com/NK2552003)**

*Now go download something cool!*

</div>

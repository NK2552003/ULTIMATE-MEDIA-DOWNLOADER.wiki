# Ultimate Media Downloader v2.1.0 - Wiki Guide

> **Hey there!** Welcome to the v2.1.0 wiki. This is written in plain English (no corporate jargon, promise). Let's dive in! 🚀

---

## Table of Contents

- [What's New in v2.1.0?](#whats-new-in-v210)
- [Platform Guides](#platform-guides)
  - [Instagram](#instagram-downloads)
  - [Pinterest](#pinterest-downloads)
  - [Reddit](#reddit-downloads)
  - [JioSaavn](#jiosaavn-downloads)
  - [Gaana](#gaana-downloads)
  - [LinkedIn](#linkedin-downloads)
- [Quick Start Guide](#quick-start-guide)
- [Common Use Cases](#common-use-cases)
- [Troubleshooting](#troubleshooting)
- [Pro Tips](#pro-tips)

---

## What's New in v2.1.0?

Okay, so here's the deal. Version 2.1.0 is basically the "download ALL the things" update. We added support for 6 new platforms and made bulk downloading actually work properly.

### The Big Picture

**Before v2.1.0:** "Let me manually download 100 Instagram posts one by one" *cries in corner*

**After v2.1.0:** "Download posts 1-50" *done in 5 minutes while you grab coffee* ☕

### What Got Added?

1. **Instagram** - Finally! Download posts, reels, stories, entire profiles
2. **Pinterest** - Because mood boards deserve to live on your hard drive
3. **Reddit** - For when you need those memes offline
4. **JioSaavn** - Indian music platform (no more Spotify-only tyranny!)
5. **Gaana** - More Indian music because why not
6. **LinkedIn** - Yes, seriously. Download posts with media.

---

## Platform Guides

### Instagram Downloads

**What You Can Download:**
- [x] Single posts (images/videos)
- [x] Reels (because TikTok isn't the only short video platform)
- [x] Stories (before they vanish in 24 hours)
- [x] IGTV videos
- [x] Entire profiles (all posts at once)
- [x] Carousel posts (those swipe ones)

**How It Works:**

```bash
umd https://instagram.com/username
```

You'll get a menu like:
```
What do you want to download?
1. All posts
2. Posts with range (e.g., 1-20)
3. Specific posts (e.g., 1,3,5,7)
4. Stories
5. Single post/reel
```

**The Cookie Thing:**

Instagram is kinda paranoid about bots (understandable). So you need to log in once:

1. The tool opens a browser
2. You log in to Instagram manually
3. Tool saves cookies
4. You never have to log in again (unless you clear cookies)

**Range Selection Explained:**

- `1-10` = First 10 posts
- `5-20` = Posts 5 through 20
- `1,3,5,7` = Only posts 1, 3, 5, and 7
- `all` = Everything (RIP your storage)

**Pro Move:**

Want to backup your own account before deleting it? Download your entire profile first. Instagram's official download takes like 3 days. This? 10 minutes.

---

### Pinterest Downloads

**What You Can Download:**
- [x] Individual pins
- [x] Entire boards (100+ pins)
- [x] User profiles (all boards)

**How It Works:**

```bash
umd https://pinterest.com/username/board-name/
```

The tool will ask: "How many pins?" 

- Type a number (e.g., `50`)
- Or just hit enter for all of them

**Behind the Scenes:**

Pinterest is REALLY hard to scrape. Like, really hard. So this tool tries 4 different methods:
1. `gallery-dl` (external tool)
2. `pinterest-downloader` (another external tool)
3. `yt-dlp` (yep, it works on Pinterest too)
4. Web scraping (7 different regex patterns!)

If method 1 fails, it tries method 2. If that fails, method 3. You get it.

**Why It's Awesome:**

- High quality images (1000px+)
- No metadata JSON files cluttering your downloads
- Real-time progress showing which pin is downloading

**Real World Use:**

Making a presentation and need inspo images? Download an entire "UI Design" board. Boom. 200 images ready to go.

---

### Reddit Downloads

**What You Can Download:**
- [x] Single posts with media
- [x] User profiles (all their posts)
- [x] Gallery posts (multiple images)
- [x] Videos (including v.redd.it)
- [x] Images (including i.redd.it)
- [x] GIFs

**How It Works:**

```bash
# Single post
umd https://reddit.com/r/funny/comments/abc123/title/

# User profile
umd https://reddit.com/user/username
```

**The PRAW Thing:**

PRAW = Python Reddit API Wrapper. Fancy way of saying "talks to Reddit properly."

You'll need to set up Reddit API credentials (one-time thing):
1. Go to reddit.com/prefs/apps
2. Create an app (name it whatever)
3. Copy client ID and secret
4. Paste into tool when prompted

**Auto-ZIP Feature:**

When downloading user profiles, everything gets zipped automatically. No 500 loose files in your Downloads folder.

**Common Use Case:**

Archiving memes from your favorite subreddit before it gets banned. We've all been there.

---

### JioSaavn Downloads

**What Is JioSaavn?**

Huge Indian music streaming platform. Like Spotify but with way more Bollywood and regional music.

**What You Can Download:**
- [x] Individual songs
- [x] Albums
- [x] Playlists

**How It Works:**

```bash
umd https://jiosaavn.com/song/xyz
```

**The YouTube Magic:**

Here's the thing - JioSaavn doesn't let you download directly (shocker). So the tool:

1. Extracts song metadata from JioSaavn
2. Searches YouTube for the song
3. Uses a scoring algorithm to find the best match
4. Downloads from YouTube
5. Embeds the JioSaavn metadata (title, artist, album, cover art)

**Scoring Algorithm:**

Matches based on:
- Song title similarity
- Artist name
- Album name
- Duration (so you don't get the 10-hour version)

**Interactive Selection:**

For albums/playlists:
```
Which songs?
1. All
2. Range (1-10)
3. Specific (1,3,5,7)
```

**Audio Quality:**

High quality by default. Embeds cover art. Properly tagged for your music library.

**Real Use:**

That new Bollywood album isn't on Spotify yet? No problem. Download from JioSaavn.

---

### Gaana Downloads

**What Is Gaana?**

Another Indian music platform. Huge catalog of Hindi, Tamil, Telugu, Punjabi, etc.

**Same Deal as JioSaavn:**
- YouTube search + matching
- Metadata embedding
- High quality audio
- Cover art

**Supports:**
- [x] Songs
- [x] Albums
- [x] Playlists
- [x] Artist pages (all their songs)

**Special Feature:**

Multiple format support - MP3, M4A, FLAC

**Character Encoding:**

Handles special characters properly. No more "रहना_है_तेरे_दिल_में.mp3" showing up as gibberish.

---

### LinkedIn Downloads

**Wait, Why LinkedIn?**

Good question! Sometimes people post videos or images on LinkedIn that you want to save. Maybe it's a conference talk, tutorial, or just cool content.

**What You Can Download:**
- [x] Post videos
- [x] Post images

**How It Works:**

```bash
umd https://linkedin.com/posts/username-activity-123456789
```

**Important Note:**

This only works for direct post URLs with media. We removed profile scraping because:
1. Selenium was causing "Bad CPU type" errors
2. LinkedIn's anti-scraping is aggressive
3. Most people just want specific posts anyway

**Real Use:**

Someone shared a great tech talk on LinkedIn? Download it before it gets deleted or LinkedIn goes down during your presentation.

---

## Quick Start Guide

### Installation

```bash
# Clone the repo
git clone https://github.com/NK2552003/ULTIMATE-MEDIA-DOWNLOADER.git
cd ULTIMATE-MEDIA-DOWNLOADER

# Run the install script
./scripts/install.sh  # macOS/Linux
.\scripts\install.bat  # Windows
```

### First Run

```bash
# Just type umd followed by any URL
umd https://instagram.com/nasa
```

### Where Do Files Go?

Default: `~/Downloads/UltimateDownloader/`

Or set custom location in `config.json`

---

## Common Use Cases

### 1. Backing Up Your Instagram Before Deleting

**Scenario:** You're going off-grid for a month but want to save your Instagram history.

```bash
umd https://instagram.com/your_username
# Choose "All posts"
# Go grab lunch, come back to find everything downloaded
```

### 2. Research / Mood Board

**Scenario:** Designing something and need reference images.

```bash
# Download 100 pins from a UI design board
umd https://pinterest.com/user/ui-inspiration/
# Type: 100
```

### 3. Archiving Reddit Gold

**Scenario:** That tutorial series on Reddit is pure gold. Archive it.

```bash
umd https://reddit.com/user/tutorial_person
# Everything gets downloaded and zipped
```

### 4. Music For Offline Road Trip

**Scenario:** 12-hour road trip, spotty service. Download playlists.

```bash
umd https://jiosaavn.com/featured/xyz-playlist
# Choose "All"
# 50 songs downloaded with proper metadata
```

### 5. Saving Your Own Content

**Scenario:** Posted something on Instagram, want a backup.

```bash
# Just download your specific post
umd https://instagram.com/p/ABC123xyz/
```

---

## Troubleshooting

### "Cookie login failed" (Instagram)

**Fix:**
1. Delete `cookies.json` in the project folder
2. Run again
3. Log in manually when browser opens
4. Make sure you don't have 2FA forcing you to use the app

### "Rate limit detected"

**What Happened:** You're downloading too fast. Platforms think you're a bot.

**Fix:** Tool auto-handles this with delays. Just wait.

### "YouTube match not found" (Music platforms)

**Why:** Song might not be on YouTube, or metadata is weird.

**Fix:** Try searching YouTube manually to see if it exists.

### "Gallery-dl not found" (Pinterest)

**What Happened:** External dependency not installed.

**Fix:**
```bash
pip install gallery-dl
```

### "PRAW credentials invalid" (Reddit)

**Fix:** Double-check your Reddit API credentials. They're case-sensitive.

### Downloads Are Slow

**Possible Reasons:**
1. Large files (4K videos take time)
2. Slow internet
3. Platform rate limiting
4. Too many parallel downloads

**Solutions:**
- Be patient
- Check config.json for parallel download settings
- Use ethernet instead of WiFi

---

## Pro Tips

### 1. Use Range Selection Smart

Don't download 1000 posts if you only want recent ones. Use ranges:
```
Range: 1-50  # Last 50 posts
```

### 2. Check Storage First

Instagram profiles can be HUGE. Check your available disk space before going wild.

### 3. Cookie Persistence

Once you log into Instagram, don't delete `cookies.json`. It's your golden ticket to not logging in every time.

### 4. Batch Operations

Write URLs to a file and process them:
```bash
# urls.txt has one URL per line
while read url; do
  umd "$url"
done < urls.txt
```

### 5. Progress Bars Are Your Friend

Don't minimize the terminal. Watch the progress bars. They show:
- Download speed
- ETA
- File names
- Success/failure

### 6. Config File Optimization

Edit `config.json` to:
- Change download directory
- Adjust parallel downloads
- Set default quality
- Enable/disable features

### 7. Use Specific URLs When Possible

Instead of:
```bash
umd https://instagram.com/username  # Downloads everything
```

Use:
```bash
umd https://instagram.com/p/ABC123/  # Just that one post
```

### 8. Keep The Tool Updated

```bash
cd ULTIMATE-MEDIA-DOWNLOADER
git pull
./scripts/install.sh
```

New versions fix bugs and add features.

### 9. ZIP Files For Organization

When downloading bulk content, let the tool create ZIPs. Easier to move/share.

### 10. Read Error Messages

Seriously. The tool gives helpful error messages. Read them before panicking.

---

## Understanding The Tech (For The Curious)

### Why Playwright For Instagram?

**Traditional scraping:** Make HTTP requests, parse HTML
**Problem:** Instagram detects this instantly

**Playwright:** Controls a real browser
**Result:** Looks like a human using Chrome

### The YouTube Scoring Algorithm

When matching music:

```python
score = (
  title_similarity * 0.4 +
  artist_similarity * 0.3 +
  album_similarity * 0.2 +
  duration_match * 0.1
)
```

Picks the highest scoring match.

### Multi-Method Fallback (Pinterest)

```
Try gallery-dl
  ↓ (if fails)
Try pinterest-downloader
  ↓ (if fails)
Try yt-dlp
  ↓ (if fails)
Try web scraping (7 different regex patterns)
  ↓ (if fails)
Give up gracefully with error message
```

### Why No Selenium?

**Old approach:** Selenium controlled browsers
**Problem:** "Bad CPU type" errors on Apple Silicon Macs

**New approach:** Playwright (modern), PRAW (APIs), or direct scraping
**Result:** Actually works on M1/M2/M3 Macs

---

## FAQ (Frequently Asked Questions)

**Q: Is this legal?**
A: You're downloading publicly accessible content. Same as saving an image in your browser. Don't redistribute copyrighted content commercially.

**Q: Will I get banned?**
A: Tool has rate limiting and delays built-in. Acts like a slow human.

**Q: Does it work on school/work WiFi?**
A: Depends on their firewall. If you can access the platform in a browser, this should work.

**Q: Can I download private Instagram accounts?**
A: Only if you're logged in and following them.

**Q: How fast is it?**
A: 50 Instagram posts in ~5-10 minutes. Depends on file sizes and internet speed.

**Q: Does it download stories before they expire?**
A: Yes! That's the whole point. Stories disappear in 24 hours, this saves them.

**Q: Can I run this on a server?**
A: Yes, but Instagram/Pinterest need a browser (Playwright). Reddit/music platforms work headless.

**Q: Does it keep trying if something fails?**
A: Yes! Auto-retry with exponential backoff. Very persistent.

**Q: Can I pause and resume?**
A: Not yet. Coming in v2.2.0.

**Q: Windows support?**
A: Yep! Install scripts for Windows included.

---

## What's Coming Next? (v2.2.0 Roadmap)

- **GUI Application:** No more terminal-only
- **Browser Extension:** One-click downloads from any page
- **Download Queue:** Pause, resume, schedule downloads
- **More Platforms:** Twitter/X, Snapchat, Discord
- **Mobile App:** Companion app for phones
- **Better Error Handling:** Even more graceful failures

---

## Contributing

Want to add a feature? Fix a bug? 

1. Fork the repo
2. Create a branch: `git checkout -b cool-feature`
3. Make changes
4. Test thoroughly
5. Submit pull request

Or just:
- Report bugs (GitHub issues)
- Suggest platforms to add
- Star the repo if you like it ⭐

---

## Credits

**Built by:** One person (me!) in spare time

**Inspired by:** Every time a third-party download site tried to give me malware

**Powered by:**
- Python (the good stuff)
- yt-dlp (MVP)
- Playwright (browser magic)
- BeautifulSoup (web scraping)
- Rich (pretty terminal output)
- Your support ❤️

---

## Final Words

This tool exists because downloading media from different platforms was a pain. Now it's not.

Star the repo if this helped you. Share it with friends. Suggest improvements.

Most importantly: Use it responsibly. Don't be the person who downloads 10,000 posts and crashes their hard drive.

Happy downloading!

---

**Last Updated:** January 2026
**Version:** 2.1.0
**License:** MIT (do whatever you want with it)
**GitHub:** https://github.com/NK2552003/ULTIMATE-MEDIA-DOWNLOADER

---

*Made with ☕ and late nights by a student who just wanted to download some memes*

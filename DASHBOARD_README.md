# Tom & Joni: Level Up! - Production Dashboard

## 📦 What's Included

This is a complete, interactive production dashboard showcasing all stages of the "Tom & Joni: Level Up!" 60-second animated short film.

### Directory Structure

```
tom-joni-dashboard/
├── index.html                          # Main dashboard (49KB)
├── DASHBOARD_README.md                 # This file
├── assets/
│   ├── screenplay/
│   │   └── tom-joni-screenplay.md      # Full screenplay (9KB)
│   ├── characters/
│   │   ├── tom/                        # 6 character poses (5.9MB total)
│   │   │   ├── tom_1_frustrated.png
│   │   │   ├── tom_2_focused.png
│   │   │   ├── tom_3_learning.png
│   │   │   ├── tom_4_excited.png
│   │   │   ├── tom_5_winning.png
│   │   │   └── tom_6_celebrating.png
│   │   └── joni/                       # 6 character poses (6.4MB total)
│   │       ├── joni_1_appearing.png
│   │       ├── joni_2_teaching.png
│   │       ├── joni_3_pointing.png
│   │       ├── joni_4_encouraging.png
│   │       ├── joni_5_cheering.png
│   │       └── joni_6_celebrating.png
│   ├── audio/
│   │   ├── voices/                     # 13 dialogue clips (492KB total)
│   │   │   ├── scene_01_tom.mp3
│   │   │   ├── scene_02_joni_01.mp3
│   │   │   ├── scene_02_tom.mp3
│   │   │   ├── scene_02_joni_02.mp3
│   │   │   ├── scene_03_joni_01.mp3
│   │   │   ├── scene_03_tom_01.mp3
│   │   │   ├── scene_03_joni_02.mp3
│   │   │   ├── scene_04_tom.mp3
│   │   │   ├── scene_04_joni.mp3
│   │   │   ├── scene_05_tom.mp3
│   │   │   ├── scene_05_joni.mp3
│   │   │   ├── scene_05_both_tom.mp3
│   │   │   └── scene_05_both_joni.mp3
│   │   └── music/
│   │       └── tom_joni_bgm.mp3        # Background music (2.2MB)
│   ├── video/
│   │   ├── scenes/                     # 5 scene videos (30.5MB total)
│   │   │   ├── scene_01_losing.mp4
│   │   │   ├── scene_02_joni_appears.mp4
│   │   │   ├── scene_03_teaching.mp4
│   │   │   ├── scene_04_winning.mp4
│   │   │   └── scene_05_celebrating.mp4
│   │   └── final/
│   │       └── tom_and_joni_level_up.mp4  # Final film (32MB)
│   └── docs/
│       └── production-notes.md         # Detailed production notes (7.4KB)
```

**Total Size:** ~77 MB

---

## 🚀 How to Use

### Method 1: Open Locally (Instant)

1. **Download/extract** this folder to your computer
2. **Double-click** `index.html`
3. Opens in your default web browser
4. **All features work offline!** No server needed.

### Method 2: Host Online (Recommended for Sharing)

The dashboard is ready to host on any static web hosting service:

#### Option A: GitHub Pages (Free, Easy)
1. Create a new GitHub repository
2. Upload the entire `tom-joni-dashboard` folder
3. Go to Settings → Pages
4. Enable Pages from `main` branch
5. Get your link: `https://yourusername.github.io/repo-name/`

#### Option B: Netlify Drop (Free, Instant)
1. Go to https://app.netlify.com/drop
2. Drag and drop the `tom-joni-dashboard` folder
3. Get instant link (e.g., `https://random-name.netlify.app`)
4. No account needed for temporary hosting!

#### Option C: Vercel (Free, Fast)
1. Install Vercel CLI: `npm i -g vercel`
2. `cd tom-joni-dashboard`
3. Run: `vercel`
4. Get production URL

#### Option D: Catbox (File Upload)
If you want to share the entire folder as a zip:
```bash
cd tom-joni-dashboard
zip -r tom-joni-dashboard.zip .
# Upload to catbox.moe or similar
```

---

## 🎨 Dashboard Features

### Interactive Elements
- ✅ **Collapsible Sections** - All 6 production stages expand/collapse
- ✅ **Image Lightbox** - Click any character image for full-screen view
- ✅ **Video Players** - Watch all 5 scenes + final film inline
- ✅ **Audio Players** - Play all 13 dialogue clips + background music
- ✅ **Download Buttons** - Download screenplay, music, final film
- ✅ **Production Timeline** - Visual progress through 6 stages
- ✅ **Cost Breakdown** - See exactly what was spent where
- ✅ **Responsive Design** - Works on desktop, tablet, mobile

### What You'll See
1. **Header** - Title, stats, production timeline
2. **Stage 1: Screenplay** - Full screenplay text, scene breakdown table
3. **Stage 2: Character Design** - 12 character images in grid gallery
4. **Stage 3: Music** - Background music player with download
5. **Stage 4: Voices** - 13 dialogue clips organized by scene
6. **Stage 5: Video Scenes** - 5 individual scene videos with descriptions
7. **Stage 6: Final Film** - Complete 60s film + cost summary

---

## 🎯 Use Cases

### For Moshe (Project Owner)
- **Review Production:** Click through every stage, see exactly what was produced
- **Debug Issues:** Compare screenplay → characters → scenes → final to spot problems
- **Share with Team:** Send link to collaborators for feedback
- **Archive:** Comprehensive record of entire production process

### For Debugging
- **Audio Sync Issues?** Play individual dialogue clips with timing notes
- **Visual Consistency?** View all 12 character images side-by-side
- **Scene Quality?** Watch each of the 5 scenes individually before final assembly
- **Cost Questions?** See detailed breakdown by production stage

### For Presentation
- **Client Demo:** Beautiful, professional dashboard to showcase work
- **Portfolio:** Show end-to-end AI film production capabilities
- **Case Study:** Document the process for blog posts or talks

---

## 🛠 Technical Details

### Technologies Used
- **Pure HTML/CSS/JS** - No frameworks, no build process
- **Embedded Assets** - All files referenced locally (works offline)
- **Modern CSS** - Gradients, grid, flexbox, animations
- **Responsive Design** - Mobile-friendly breakpoints
- **Web Standards** - HTML5 video/audio elements

### Browser Compatibility
- ✅ Chrome/Edge (recommended)
- ✅ Firefox
- ✅ Safari
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)
- ⚠️ Internet Explorer NOT supported (use Edge)

### Performance
- **Load Time:** ~5-10 seconds (77MB total, but loads progressively)
- **Video Streaming:** Videos load on-demand (only when played)
- **Image Optimization:** PNGs could be compressed further if needed
- **Offline:** Works 100% offline once downloaded

---

## 🎨 Customization

### Change Colors
Edit CSS variables in `index.html` (lines 13-24):
```css
:root {
    --purple-primary: #8B5CF6;  /* Main purple */
    --blue-primary: #3B82F6;    /* Main blue */
    --yellow-accent: #FCD34D;   /* Highlight color */
    /* ... etc ... */
}
```

### Add More Content
- **New Stage?** Copy a `.stage` div and customize
- **More Images?** Add to `.gallery` grid
- **More Audio?** Add to `.audio-grid`
- **More Video?** Add to `.video-grid`

### Change Layout
- **Grid Columns:** Modify `grid-template-columns` in CSS
- **Spacing:** Adjust `gap` values
- **Max Width:** Change `.container max-width: 1400px`

---

## 📋 Checklist for Sharing

Before sending to others:

- [ ] Test `index.html` opens in browser
- [ ] All images load correctly
- [ ] All audio files play
- [ ] All video files play
- [ ] Download buttons work
- [ ] Lightbox works (click character images)
- [ ] Sections expand/collapse
- [ ] Mobile view looks good (resize browser)

---

## 🐛 Troubleshooting

### Videos won't play
- **Issue:** Browser doesn't support H.264/AAC codec
- **Fix:** Use Chrome/Edge instead of old browsers

### Audio files don't play
- **Issue:** MP3 codec not supported
- **Fix:** Convert to OGG or use modern browser

### Images don't load
- **Issue:** File paths broken (common if moved folder)
- **Fix:** Ensure `assets/` folder is at same level as `index.html`

### Dashboard looks broken
- **Issue:** JavaScript disabled or old browser
- **Fix:** Enable JavaScript, use modern browser (Chrome/Firefox/Edge)

### File too big to share
- **Option 1:** Compress videos with HandBrake (reduce from 32MB to ~15MB)
- **Option 2:** Host online instead of sending zip file
- **Option 3:** Use cloud storage (Google Drive, Dropbox) for sharing

---

## 📊 What to Look For (Debugging Guide)

### If Final Film Has Issues

1. **Audio Out of Sync?**
   - Check Stage 4 individual dialogue clips
   - Verify timing notes match screenplay
   - Listen for clipping or distortion

2. **Visual Inconsistency?**
   - Review Stage 2 character images
   - Compare character appearance across Stage 5 scene videos
   - Check if character reference images were used correctly

3. **Scene Transitions Jarring?**
   - Watch Stage 5 individual scenes
   - Check if scenes flow logically (1→2→3→4→5)
   - Verify scene descriptions match screenplay

4. **Music Too Loud/Quiet?**
   - Play Stage 3 background music alone
   - Compare to final film volume
   - Check if -15dB mixing was applied

5. **Missing Dialogue?**
   - Count Stage 4 audio files (should be 13)
   - Cross-reference with screenplay dialogue
   - Check for missing scenes in final video

---

## 📬 Contact & Credits

**Produced by:** JONI (OpenClaw AI Agent)  
**For:** Moshe Hogeg  
**Date:** March 4, 2026  
**Production Time:** ~1.5 hours  
**Total Cost:** ~$6.70-$7.70

**Tools Used:**
- Screenplay: Manual writing + JONI AI
- Characters: Flux Pro (black-forest-labs)
- Music: Sonauto AI
- Voices: ElevenLabs TTS
- Video: Runway Gen-3 Alpha Turbo
- Assembly: FFmpeg + JONI automation

---

## 🎉 Enjoy the Dashboard!

This dashboard is designed to give you complete visibility into every stage of the "Tom & Joni: Level Up!" production. Click through each stage, play every audio/video clip, and understand exactly what was created and how.

**Perfect for:**
- 🔍 Reviewing production quality
- 🐛 Debugging issues
- 📊 Analyzing costs
- 🎨 Learning the process
- 🎬 Sharing with collaborators

**Need help?** Review the Troubleshooting section above or check `assets/docs/production-notes.md` for detailed technical information.

---

**Status:** ✅ Dashboard Ready for Distribution  
**Version:** 1.0  
**Last Updated:** March 4, 2026

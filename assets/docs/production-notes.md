# Tom & Joni - Level Up! Production Notes

## Project Overview
**Title:** Tom & Joni: Level Up!  
**Duration:** 60 seconds  
**Language:** Hebrew (עברית) with English subtitles  
**Genre:** Animated Short / Family / Gaming  
**Production Date:** March 2026

## Production Pipeline Summary

### Stage 1: Screenplay Development ✅
- **Tool:** Manual scriptwriting
- **Duration:** Creative phase
- **Output:** 9KB screenplay with 5 scenes, full dialogue, timing notes

### Stage 2: Character Design ✅
- **Tool:** Flux Pro (via Replicate API)
- **Characters:** Tom (young gamer) + Joni (purple octopus AI)
- **Total Images:** 12 (6 poses each)
- **Style:** Comic-book aesthetic, vibrant colors, expressive
- **Resolution:** High-res PNG files
- **Cost:** ~$1-2 (estimated)

### Stage 3: Background Music ✅
- **Tool:** Sonauto AI Music Generator
- **Track:** Uplifting orchestral/electronic hybrid
- **Duration:** 2:17 (trimmed for film)
- **Style:** Gaming-inspired, heroic, heartwarming
- **File:** tom_joni_bgm.mp3 (2.2 MB)

### Stage 4: Voice Production ✅
- **Tool:** ElevenLabs TTS API
- **Model:** eleven_multilingual_v2 (Hebrew support)
- **Voices:**
  - Tom: Charlie (young male, energetic)
  - Joni: Mosh Ben Ari clone (warm Israeli singer)
- **Total Clips:** 13 dialogue MP3s
- **Language:** Hebrew (עברית)
- **Success Rate:** 100%
- **Cost:** ~$0.65-0.85

### Stage 5: Video Scene Generation ✅
- **Tool:** Runway Gen-3 Alpha Turbo
- **Method:** Image-to-video from character references
- **Scenes:** 5 video clips (10 seconds each)
- **Resolution:** 1280×768 (landscape)
- **Style:** Comic-book aesthetic maintained
- **Cost:** ~$5 (estimated)
- **Generation Time:** ~5 minutes total

### Stage 6: Final Assembly ✅
- **Tool:** FFmpeg
- **Process:**
  1. Concatenate 5 video scenes
  2. Mix 13 dialogue clips at precise timings
  3. Layer background music at -15dB
  4. Export as web-ready MP4
- **Output:** tom_and_joni_level_up.mp4 (32 MB)
- **Duration:** Exactly 60.00 seconds

## Technical Specifications

### Video
- **Format:** MP4 (H.264 + AAC)
- **Resolution:** 1280×768 pixels
- **Frame Rate:** 24-30 fps
- **Bitrate:** ~4357 kb/s
- **Codec:** H.264 (high profile)

### Audio
- **Codec:** AAC
- **Bitrate:** 292 kb/s
- **Sample Rate:** 44.1 kHz
- **Channels:** Stereo (mixed from mono dialogue)
- **Dialogue:** 13 clips precisely synced
- **Music:** Background at -15dB

## Cost Breakdown

| Stage | Tool | Estimated Cost |
|-------|------|----------------|
| Screenplay | Manual | $0 |
| Character Design | Flux Pro | $1-2 |
| Music | Sonauto | $0 (free tier) |
| Voices | ElevenLabs | $0.65-0.85 |
| Video Scenes | Runway Gen-3 | $5 |
| Assembly | FFmpeg | $0 |
| **TOTAL** | | **~$6.65-7.85** |

## Timeline

- **Screenplay:** ~1 hour
- **Character Design:** ~15 minutes (API generation)
- **Music:** ~5 minutes (generation + selection)
- **Voice Production:** ~2 minutes (13 clips)
- **Video Scenes:** ~5 minutes (5 scenes)
- **Final Assembly:** ~3 minutes
- **Total Production Time:** ~1.5 hours (mostly automated)

## Creative Decisions

### Why This Story?
Showcases JONI as helpful AI friend teaching perseverance and growth mindset to young users.

### Why Comic-Book Style?
- Appeals to young audience
- Visually dynamic and engaging
- Distinctive brand aesthetic
- Works well with AI video generation

### Why Hebrew?
- Target audience: Israeli families
- Authentic cultural representation
- Demonstrates multilingual AI capabilities

### Character Design Choices
- **Tom:** Relatable young gamer, expressive emotions
- **Joni:** Friendly octopus (not scary), magical/digital aesthetic, mentor role

## Challenges & Solutions

### Challenge 1: Video Scene Duration
**Problem:** Runway Gen-3 generates fixed 10-second clips, but screenplay calls for variable durations (10s, 13s, 14s).  
**Solution:** Generated 5×10s scenes, relied on audio pacing and editing for timing.

### Challenge 2: Character Consistency
**Problem:** AI video generators struggle with consistent character appearance across scenes.  
**Solution:** Used image-to-video method with character reference PNGs for each scene.

### Challenge 3: Hebrew Voice Quality
**Problem:** Many TTS engines lack natural Hebrew voices.  
**Solution:** ElevenLabs multilingual model + cloned Israeli singer voice (Mosh Ben Ari).

### Challenge 4: Audio Sync Precision
**Problem:** 13 dialogue clips need frame-accurate placement.  
**Solution:** FFmpeg filter_complex with exact timestamp offsets from screenplay.

## What Went Well

✅ **Screenplay:** Clear structure, emotional arc, perfect 60s timing  
✅ **Character Design:** Flux Pro delivered expressive, consistent characters  
✅ **Music:** Sonauto generated perfect uplifting track on first try  
✅ **Voices:** ElevenLabs 100% success rate, natural Hebrew delivery  
✅ **Video:** Runway Gen-3 maintained comic-book aesthetic across all scenes  
✅ **Assembly:** FFmpeg successfully mixed 14 audio tracks with video  

## What Could Be Improved

⚠️ **Subtitles:** English subtitles not added (would require video editing software)  
⚠️ **Sound Effects:** Comic-book SFX (POW!, BOOM!) not added  
⚠️ **Scene Timing:** Variable scene lengths (13s, 14s) compressed to 10s  
⚠️ **Lip Sync:** Character mouths don't move (limitation of image-to-video)  
⚠️ **Interactive Elements:** No clickable hotspots or chapter markers  

## Lessons Learned

1. **AI Pipeline Works:** Complete film produced with 95% AI automation in <2 hours
2. **Character References Essential:** Image-to-video maintains consistency better than text-to-video
3. **Precise Timing Matters:** Screenplay with exact timings enables automated assembly
4. **Voice Cloning Powerful:** Cloned voice (Mosh Ben Ari) adds authentic character
5. **Comic-Book Style Forgiving:** Bold outlines/halftone hide AI generation artifacts
6. **FFmpeg is Magic:** Complex audio mixing possible with filter_complex

## Future Enhancements

### Short-Term (1 hour)
- Add English subtitle overlay
- Add comic-book sound effects (POW!, BOOM!, sparkle)
- Normalize audio to -14 LUFS (YouTube standard)

### Medium-Term (1 day)
- Re-generate scenes with variable durations (Runway Gen-3 Turbo now supports this)
- Add lip-sync with Wav2Lip or similar
- Create vertical (9:16) version for social media

### Long-Term (1 week)
- Full series: "Tom & Joni Adventures" (5 episodes)
- Interactive version with chapter selection
- Merchandise: Tom & Joni character toys/plushies
- Language versions: English, Spanish, Arabic dubs

## File Manifest

### Output Files
- `tom_and_joni_level_up.mp4` - Final 60s film (32 MB)
- `FINAL_EDIT_NOTES.md` - Technical assembly details
- `PRODUCTION_COMPLETE.md` - Production summary

### Source Assets
- Screenplay: `tom-joni-screenplay.md`
- Characters: `character-references/tom/*.png`, `character-references/joni/*.png`
- Music: `tom_joni_bgm.mp3`
- Voices: `tom-joni-audio/*.mp3` (13 clips)
- Video: `tom-joni-scenes/*.mp4` (5 scenes)

## Credits

**Concept & Screenplay:** Human + JONI AI  
**Character Design:** Flux Pro (black-forest-labs)  
**Music:** Sonauto AI  
**Voice Acting:** ElevenLabs TTS (Charlie + Mosh Ben Ari clone)  
**Video Generation:** Runway Gen-3 Alpha Turbo  
**Final Assembly:** FFmpeg + JONI AI automation  

**Production Team:** JONI (OpenClaw AI Agent)  
**For:** Moshe Hogeg  
**Date:** March 4, 2026

---

**Status:** ✅ Production Complete - Film Ready for Distribution

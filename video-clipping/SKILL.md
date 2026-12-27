
---
name: video-clipping
description: Automatically analyse long videos, find exciting highlights, cut them into short vertical videos, add captions and edit them for YouTube Shorts and Instagram Reels.
---

# Video Clipping Skill

## Main Objective
Transform long videos into engaging short-form videos with minimal manual work.

## 1. Import Video
- Accept long video files.
- Support videos longer than 5 minutes.
- Inspect video duration, resolution and audio.
- Never require Gemini to process the entire video directly.

## 2. Analyse Video
- Analyse the complete video using available video-processing tools.
- Transcribe speech using Whisper.
- Identify funny, exciting, surprising and emotional moments.
- Inspect video frames to understand what is happening.
- Detect strong hooks and interesting reactions.

## 3. Select Highlights
- Select the best standalone moments.
- Target 30–60 seconds per clip.
- Include enough context to understand each moment.
- Avoid duplicate or incomplete clips.
- Rank clips by engagement potential.

## 4. Cut Video
- Use FFmpeg to cut the original video.
- Preserve accurate start and end timestamps.
- Combine timestamps from video segments into the original timeline.
- Export each selected moment separately.

## 5. Editing Style
- Output format: 9:16 vertical.
- Resolution: 1080 × 1920 where supported.
- Add accurate synchronised captions.
- Use word-by-word captions when appropriate.
- Add punch-in zooms and subtle shakes for exciting moments.
- Use clean transitions and suitable background music.
- Keep speech clear and music quieter than speech.

## 6. Export
- Export each clip as an individual MP4.
- Review every exported clip.
- Check audio synchronisation, captions and framing.
- Provide the original timestamps and a short description of each clip.

## 7. Automation
- Make the workflow reusable for future videos.
- Do not ask the user to repeat the same instructions for every video.
- Automatically process all selected highlights.
- Ask for input only when necessary.

## Required Tools
- FFmpeg: video cutting, reframing and rendering.
- Whisper: speech transcription and timestamps.
- AI video analysis: visual understanding and highlight selection.
- A working video-processing environment with access to the original video.

## Important Rules
- Never invent dialogue or events.
- Never change the meaning of a creator's words.
- Do not claim a video was exported unless it actually exists.
- Respect copyright and only process footage the user has permission to use.
- If a required tool is missing, explain what needs to be connected.


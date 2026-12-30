# Mr. Abhi AI Video Studio

A free, phone-friendly, browser-based video maker. No API key, subscription, or laptop required.

## What it does
- Runs as a static website in Android Chrome (also desktop browsers).
- Build vertical 9:16, square 1:1, or landscape 16:9 videos.
- Add multiple scenes with text, background colours, and uploaded images.
- Add your own MP3/WAV audio track.
- Choose a simple on-screen illustrated character (Aarav, ghost, shadow, or mother).
- Preview spoken dialogue with the Hindi/other text-to-speech voices installed on the phone/browser.
- Preview the timeline and record the composition to a **WebM** video in the browser.
- Download the result. WebM is the browser-native export; convert to MP4 later with a free editor if required.
- Includes starter scene templates for horror, history, facts, motivation, and product promos.

## Important honest limits
This project does not run a generative video model on GitHub. GitHub Pages hosts the app, not a free GPU. It creates edited videos from your own images, text, and uploaded audio. Character drawings are simple canvas illustrations, not photorealistic AI actors. Browser text-to-speech is a listen-only preview and is not recorded into the exported video; upload a recorded MP3/WAV to include voice in the final export. AI scripts, image prompts, and shot plans can be prepared in ChatGPT; generating realistic AI video clips may require a separate service or capable GPU.

Browser support for recording varies. Use current Chrome and allow downloads. Keep the page open while rendering. Large images and long videos may exceed phone memory. For best results use 5–15 scenes and modest image sizes.

## Use it on your phone
1. Open the repository on GitHub.
2. Open **Settings → Pages**.
3. Under Build and deployment choose **Deploy from a branch**.
4. Select branch **main**, folder **/(root)**, then Save.
5. Wait for the Pages URL to appear. Open it in Chrome.
6. Add scenes, upload images/audio, preview, then press **Render & Download WebM**.

If GitHub Pages is not enabled, the app files remain in the repository and can still be previewed locally by opening `index.html` in a compatible browser (some browsers restrict local file features).

## Privacy
All media stays in your browser. This app does not upload your files to a server. Do not put API keys or passwords into the repository.

## Project
Brand: **Mr. Abhi**. Open-source starter project; review third-party assets and licensing before publishing content.

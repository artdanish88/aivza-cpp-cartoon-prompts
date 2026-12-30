# A 3D cartoon made with C++ code: 10 prompts

![What if your shadow was stronger than you?](media/film.gif)

"What if your shadow was stronger than you?" is a 12 second cartoon. Every picture in it is painted by C++ code that Claude wrote. No 3D software, no 3D models, no image files. FFmpeg only packs the finished pictures into a video. ([Small MP4](media/film.mp4))

**The prompts are in [prompts.md](prompts.md).**

## What you need
- An AI that can run code on your PC and look at its own pictures, such as Claude Code. A plain chat window is not enough. We tested with Claude. We did not test these prompts in Codex.
- A C++ compiler. On Windows: the free Microsoft C++ Build Tools.
- FFmpeg (free).
- A new, empty folder.

We did not measure what the AI costs. Check the limits of your own plan first.

## How to use
1. Open the empty folder in your AI app.
2. Paste prompt 1. Wait, and look at the picture.
3. If it is ugly, say what is ugly. Go on only when it is better.
4. Continue to prompt 10.

## What we measured (30 December 2026)
- A fresh AI agent (Claude Sonnet) got the ten prompts in an empty folder and finished in 22.6 minutes; its film got 6.5 out of 10 from our tester. It worked alone and fast. You will need more time.
- 8 prompts worked as written, prompts 8 and 10 only partly (test size 960x540; the next story only as a preview).
- Afterwards the beginning of prompt 1 and the wording of prompt 10 were changed. Those two changes are untested.

## Known weak points of our film
No sound. The walk is clean but a bit stiff. Closed eyes look like two balls. The bus is already in the air when the last shot starts.

## Video and guide
- First video about C++ animation with Claude: https://youtu.be/K8_Bq2yhUiY
- The video for this page: https://youtu.be/WNU9ge3KKQU

## Licence
MIT, see [LICENSE](LICENSE).

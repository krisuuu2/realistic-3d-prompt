# A realistic 3D scene, built with code only

You ask Claude for a realistic scene and you get plastic hills and a flat blue lake. These are the ten things missing from your prompt.

![Left: the same valley without the ten steps. Right: with all ten.](images/before_after.jpg)

*The valley from my reel. Left: without the ten steps. Right: with all ten. It is all three.js code: no photos, no downloaded models, no AI pictures.*

## How to use it

1. Open [PROMPT.md](PROMPT.md) and copy all of it.
2. Paste it into Claude. Claude Code works best, because it can open the page and look at its own work.
3. When it's done, open the HTML file in your browser.

## What you can expect

I gave an earlier wording of this prompt to a fresh Claude Opus 5.6 that had never seen my code. This is what it built:

<img src="images/fresh_claude.jpg" width="360" alt="A valley at golden hour with a lake, a waterfall, a cabin and a flower meadow">

After that test I made the wording clearer. That was one test, so your valley will look different.

## The ten steps

| | Step | What it changes |
|---|---|---|
| 1 | Displacement | smooth hills become real mountains |
| 2 | Procedural textures | rock, moss and snow |
| 3 | Alpha-cut foliage | every branch gets its needles |
| 4 | Instancing | a few tufts of grass, copied thousands of times |
| 5 | Soft shadows | the cliff blocks the sun |
| 6 | Subsurface scattering | light shines through the flowers |
| 7 | Planar reflection | the lake turns into a mirror |
| 8 | Animated normals | the water moves |
| 9 | Volumetric fog | mist on the lake at golden hour |
| 10 | Emissive and bloom | the windows glow |

## If it looks wrong, send Claude one of these

- **It looks like a kids' game:** "Make the rock less smooth: add finer noise to the texture and the bump, and more ridges to the mountains."
- **The trees look like cones:** "Look at one tree up close. Rebuild the branch card with more and thinner needles."
- **Everything is grey or milky:** "Less fog near the camera, darker shadows, more contrast."
- **The water looks like plastic:** "Smaller ripples, more reflection at flat angles, darker lake bed."
- **It is too slow:** "Keep the look, but halve the grass and the far trees."

## Good to know

- It works best when Claude can see its own work, for example in Claude Code with a browser it can take screenshots with. Without that, paste a screenshot back and say what looks fake.
- One test on a fresh Claude Opus 5.6 took 6 rounds of looking and fixing. The page took about half a minute to load.
- You will not get exactly the valley from the video. That one took many rounds of fixing, and its frames were rendered slowly, not live.
- Any other place works too: change the scene paragraph and keep the ten steps.

---

Made by Kris, [@aipractically](https://www.instagram.com/aipractically/) on Instagram. The idea of adding one step at a time comes from a reel by @promptroad. MIT license.

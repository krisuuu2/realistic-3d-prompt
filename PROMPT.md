Build a realistic mountain valley in three.js, in one HTML file that opens in a browser. Use code only: no photos, no downloaded models, no texture files. Draw every texture in the code (canvas or shader).

**The scene.** A lake in the middle, a steep rock cliff with a waterfall on the far shore, a little right of the middle, a pine forest on both shores, high snowy mountains behind it that fill the upper third of the picture, a small log cabin with a dock on the left shore, and a flower meadow close to the camera. The camera stands low in the meadow, about eye height, and looks across the lake, with a clear view of the cabin and the waterfall. Make it work in a tall phone picture (9:16) and in a wide one. Late golden hour: a low sun from the left and slightly behind the mountains, so grass and petals are lit from behind and the snow gets warm light. Let me orbit the camera a little, and move it slowly by itself when I don't touch it.

**Use all ten of these. Each one fixes something specific.**

1. **Displacement.** Move the points of a dense ground mesh (at least 500 × 500, denser near the camera) with ridged noise for the peaks and soft fractal noise for the hills. Mountains need sharp ridges and gullies, not smooth bumps. Build the cliff as its own mesh, because a height map can't make a vertical wall.
2. **Procedural textures.** Mix rock, moss, grass and snow in the ground shader by height and by steepness: snow only on high, flat places, bare rock on steep walls, wet dark stones at the waterline. Use at least three sizes of noise, and add a bump from the same noise.
3. **Alpha-cut foliage.** Draw one spruce branch with hundreds of needles on a canvas, and use it as a cut-out card. Build each tree from about 25 rings of these branches, shorter towards the top. No cones.
4. **Instancing.** Make 3 or 4 different grass tufts and copy them 10,000 times or more with InstancedMesh. Give every copy its own turn, size and colour. Do the same with the trees, the flowers and the stones.
5. **Soft shadows.** One sun with a 4096 shadow map and soft edges. The cliff, the trees and the cabin must throw shadows, and the shade must be cool blue, not black.
6. **Subsurface scattering.** Leaves, grass and petals glow when the sun is behind them. Add light from the back side of each leaf in the shader, a little yellower than the leaf itself.
7. **Planar reflection.** Render the scene mirrored at the water line and use it on the lake. Reflect more at flat angles and show the dark lake bed when looking down.
8. **Animated normals.** Two or three layers of moving noise bend that reflection. Make the ripples stronger near the waterfall, and strong enough to see from the camera.
9. **Volumetric fog at golden hour.** Thin mist that lies on the lake, thicker in some places, and a warm haze that turns the far mountains paler and bluer. The near part of the picture stays clear and dark: no white haze over everything.
10. **Emissive and bloom.** The cabin windows and the lamps on the dock glow in warm orange. Bloom only on these bright things, and keep it small.

**Finish.** ACES tone mapping, sRGB output, deep darks, one clear warm and cool contrast. The sky is a gradient with drawn clouds, and the same sky lights the scene.

**Work like this.** Build the steps in the order above. If you can take screenshots, take one after every two or three steps, look at it, and fix what looks fake before you go on. If you can't, ask me for a screenshot. Check that nothing floats above the ground, that no tree stands in the water or on the cliff wall, and that the browser console has no errors. Aim for 30 frames a second on a normal laptop with a graphics card. If it runs slowly, use fewer copies far away, never fewer near the camera.

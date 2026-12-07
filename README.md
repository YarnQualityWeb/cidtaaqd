# cidtaaqd

`index.html` is the animated mascot: one self-contained file with no build step and no network requests. Open it in a browser.

- Click or tap the mascot and it gets angry.
- The dock, or keys 1 to 7, switch between Calm, Watching, Tongue, Sleeping, Clowning, Scared and Angry.
- `index.html?still` shows the frozen rest pose, which is the reference picture.

The body is rebuilt from parts measured on the reference picture rather than from its pixels: two smooth colour fields (the glass, and the creature inside it), the bright rim as a profile along the shell edge, and both outlines as curves. Shape, gradient, glow and outline are the picture's own, but every edge is drawn at the display's resolution, so it stays sharp on high-density screens and carries none of the picture's compression blocks.

The cross is the mouth, closed. It is drawn as two lips that meet in the middle; to open, the cross folds flat and the lips part, and the tongue comes out between them. Eyes, mouth and every effect are drawn live in WebGL 2. Tweens run on GSAP, which is inlined.

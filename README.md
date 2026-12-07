# cidtaaqd

`index.html` is the animated mascot: one self-contained file with no build step and no network requests. Open it in a browser.

- Click or tap the mascot and it gets angry.
- The dock, or keys 1 to 7, switch between Calm, Watching, Tongue, Sleeping, Clowning, Scared and Angry.
- `index.html?still` shows the frozen rest pose, which is the reference picture.

The body is drawn from the reference picture's own pixels, so shape, gradient, glow and outline are the original; eyes, mouth and every effect are drawn live in WebGL 2. Tweens run on GSAP, which is inlined.

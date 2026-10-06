# Shader Bootcamp — a 12-hour GLSL crash course

An interactive, single-file crash course on writing **GLSL fragment shaders**. It's meant for someone who has a shader competition (or a game jam, or a demo) coming up and about 12 hours to go from zero to a good entry.

Each chapter pairs a short lesson with a working example shader. You can load the example into a live editor, change it, and see the result straight away in a WebGL preview.

```
┌──────────────────────────────────────────────────────────────────────┐
│ SHADERBOOTCAMP                    TIME REMAINING 11:42:07  ▓▓▓░░░░░  │
├──────────────┬───────────────────────────────────────────────────────┤
│ FUNDAMENTALS │  Lesson text, code snippets, tips & gotchas           │
│  01 Shader?  │                                                       │
│  02 Coords   │  [← PREV] [NEXT CHAPTER →] [▶ TRY EXAMPLE]            │
│ SHAPES       ├───────────────────────────┬───────────────────────────┤
│  03 SDF      │ ⚡ GLSL FRAGMENT SHADER   │ ◉ LIVE PREVIEW    60 fps  │
│ COLOR        │                    ▶ RUN  │                           │
│  04 Palettes │  precision mediump float; │      (WebGL canvas)       │
│ ...          │  ...                      │                           │
└──────────────┴───────────────────────────┴───────────────────────────┘
                                                        [⚡ CHEATSHEET]
```

---

## Quick start

You don't need to build or install anything, and there are no dependencies.

```bash
git clone <this-repo-url> learn-shaders
cd learn-shaders
open shader-crashcourse.html        # macOS
# xdg-open shader-crashcourse.html  # Linux
# start shader-crashcourse.html     # Windows
```

Opening the file straight from disk (`file://`) works. If you'd rather serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/shader-crashcourse.html
```

**Requirements:** a modern browser with WebGL 1 (any current Chrome, Firefox, Safari or Edge). Fonts load from Google Fonts. If you're offline, the page falls back to the system monospace and sans-serif fonts and still works.

---

## Using the app

| Element | What it does |
|---|---|
| **Sidebar** | Lists the chapters, grouped by category. Click one to jump to it. A chapter gets a "done" marker once you navigate away from it. |
| **Lesson panel** | The chapter's explanation, annotated code, 💡 tips and ⚠ gotchas. |
| **▶ TRY EXAMPLE** | Loads the chapter's example shader into the editor and runs it. |
| **Editor** | A plain textarea holding the fragment shader source. |
| **▶ RUN** / `Ctrl+Enter` / `⌘+Enter` | Compiles and runs whatever is in the editor. |
| `Tab` | Inserts two spaces instead of moving focus. |
| **Error bar** | If compilation fails, shows the first lines of the GLSL compiler log. The last working shader keeps rendering. |
| **Live preview** | A full-canvas WebGL render with an FPS counter. |
| **⚡ CHEATSHEET** | A slide-out quick reference for the GLSL functions and idioms you'll use most. |
| **Timer** | A 12-hour countdown that starts when you open the page. The progress bar shows how much of the 12 hours has passed. |

### Suggested workflow

1. Read a chapter.
2. Click **▶ TRY EXAMPLE** and watch it run.
3. Change one number, press `Ctrl+Enter`, and see what changed. Repeat until you can predict the result before you run it.
4. Move on to the next chapter.

---

## Curriculum

| # | Chapter | Category | What you learn | Example shader |
|---|---|---|---|---|
| 01 | What Even IS a Shader? | Fundamentals | The per-pixel mental model, uniforms, `gl_FragCoord`, GLSL types, the `1` vs `1.0` gotcha | Animated UV gradient |
| 02 | Coordinate Systems | Fundamentals | 0→1 UVs, −1→1 space, aspect-corrected centered space, translate/scale/rotate, tiling with `fract()` | Rotating grid of radial tiles |
| 03 | Drawing Shapes with SDF | Shapes | Signed distance fields; circle, box, ring and line SDFs; union and subtraction; antialiasing with `smoothstep`; glow; contour lines | Pulsing glowing circle with animated contours |
| 04 | Color & Palettes | Color | Cosine palettes, gamma correction, tonemapping, vignette, chromatic aberration | Fractal neon rings (the classic "kishimisu" pattern) |
| 05 | Noise & Randomness | Advanced | Hash functions, value noise, FBM, domain warping | Domain-warped FBM "marble/smoke" |
| 06 | Animation Patterns | Animation | Sine/triangle/saw/bounce waves, ripples, scrolling, spirals, polar coordinates, zoom loops | Spinning polar tunnel |
| 07 | Intro to Raymarching | Advanced | Sphere tracing, scene SDFs, normals from central differences, Lambert and specular lighting, 3D primitives, twist | Orbiting camera around a twisting rounded box, with fog |
| 08 | Competition Strategy | Strategy | What judges reward, a copy-paste "winning stack", symmetry and kaleidoscope tricks, a 12-hour time budget | The full winning stack with a vignette |

---

## Writing shaders in the editor

The editor expects a **WebGL 1 / GLSL ES 1.00** fragment shader. The runtime provides:

| Uniform | Type | Meaning |
|---|---|---|
| `iTime` | `float` | Seconds since the shader was last (re)compiled |
| `iResolution` | `vec2` | Canvas size in pixels (`width`, `height`) |

A minimal shader:

```glsl
precision mediump float;
uniform float iTime;
uniform vec2 iResolution;

void main() {
  vec2 uv = (gl_FragCoord.xy - 0.5 * iResolution) / iResolution.y;
  vec3 col = 0.5 + 0.5 * cos(iTime + uv.xyx + vec3(0, 2, 4));
  gl_FragColor = vec4(col, 1.0);
}
```

Some things to know:

- **Declare the uniforms yourself.** The runtime doesn't add any header, so `precision` and the two `uniform` lines have to be in your source.
- **Output goes to `gl_FragColor`.** This is WebGL 1, so `out vec4 fragColor` and `#version 300 es` won't compile.
- **Porting from Shadertoy:** Shadertoy uses `void mainImage(out vec4 fragColor, in vec2 fragCoord)`, and its `iResolution` is a `vec3`. To port a shader, rename `mainImage` to `main`, replace `fragCoord` with `gl_FragCoord.xy`, write to `gl_FragColor`, and use `iResolution.xy` as a `vec2`. `iMouse`, `iChannel0..3` and `iFrame` aren't available.
- **Loops** in GLSL ES 1.00 need constant bounds, for example `for (int i = 0; i < 5; i++)`.

---

## How it works

The whole app is in [shader-crashcourse.html](shader-crashcourse.html): inline CSS, markup and vanilla JavaScript, with no framework and no build step.

### Rendering pipeline

```
editor text ──► compileShader(FRAGMENT) ─┐
VERT (fixed) ─► compileShader(VERTEX)  ──┴─► linkProgram ─► useProgram
                                                              │
     one oversized triangle  [-1,-1, 3,-1, -1,3]  ◄───────────┘
     covers the whole viewport (no quad seam, 3 vertices)
                                                              │
requestAnimationFrame loop:                                   ▼
  set iTime, iResolution ─► drawArrays(TRIANGLES, 0, 3) ─► FPS counter
```

- **Vertex shader:** a fixed pass-through (`gl_Position = vec4(p, 0, 1)`). All the visual work happens in the fragment shader.
- **Full-screen triangle:** one triangle that extends past the clip-space bounds, so it covers the screen with three vertices and no diagonal seam.
- **Errors:** compile and link failures throw the GL info log, and `runShader()` catches it and shows it in the error bar. The render loop isn't stopped, so the previously bound program keeps drawing until a compile succeeds.
- **Resizing:** the canvas matches the preview pane on window resize.

### Code map

| Section (in the `<script>` block) | Responsibility |
|---|---|
| `const lessons = [...]` | All course content. Each entry has `id`, `title`, `subtitle`, `category`, `body` (an HTML string) and `shader` (a GLSL string). |
| `initGL`, `resizeCanvas` | Get the WebGL context and size the canvas |
| `compileShader`, `buildProgram`, `runShader` | Compile, link and bind the program, and report errors |
| `startRender` | The animation loop, uniform updates and FPS counter |
| `buildSidebar`, `goTo`, `renderLesson`, `loadExample` | Navigation and lesson rendering |
| `updateTimer` | The 12-hour countdown and progress bar |
| `toggleRef`, `handleTab` | The cheatsheet drawer and editor keyboard shortcuts |

### Theming

Colors are CSS custom properties on `:root`:

```css
--bg, --panel, --border     /* surfaces */
--accent   #00ffe1          /* cyan  */
--accent2  #ff2d78          /* pink  */
--accent3  #ffe100          /* yellow (timer, final CTA) */
--text, --dim, --success
```

Lesson bodies use syntax-highlight classes in their `<pre>` blocks: `.kw` keyword, `.ty` type, `.fn` function, `.nm` number, `.cm` comment. They also use these callout components: `.tip-box`, `.warn-box`, `.formula-grid` and `.formula-card`.

---

## Adding or editing a chapter

Add an object to the `lessons` array. The sidebar, numbering, category headers and prev/next buttons all update automatically.

```js
{
  id: 'my-chapter',
  title: 'Voronoi Cells',
  subtitle: 'Chapter 09 — Cellular Patterns',
  category: 'ADVANCED',          // consecutive lessons with the same category share a header
  body: `
    <p>Explanation…</p>
    <h3>Subheading</h3>
    <pre><span class="ty">float</span> d = <span class="fn">length</span>(uv);</pre>
    <div class="tip-box"><div class="tip-label">💡 TIP</div>…</div>
  `,
  shader: `precision mediump float;
uniform float iTime;
uniform vec2 iResolution;

void main() {
  // …
  gl_FragColor = vec4(1.0);
}`
}
```

Guidelines:

- Keep every example self-contained and declare `iTime` and `iResolution` in it.
- Test the example in the app before committing. A broken example shows a compile error as soon as someone clicks **TRY EXAMPLE**.
- `body` is injected with `innerHTML`, so escape `<` as `&lt;` inside prose. Inside `<pre>`, a `<` followed by a space or digit is fine.
- To change the countdown length, edit `TOTAL_HOURS`.

---

## Known limitations

- **Nothing is saved.** Reloading the page restarts the 12-hour timer, clears completed chapters and throws away your edits. Copy anything you want to keep somewhere else.
- **The progress bar tracks time, not chapters.** `goTo()` sets it from completed chapters, but `updateTimer()` overwrites it with elapsed time every second.
- **A chapter is marked done when you leave it**, not when you finish it.
- **WebGL 1 only.** There's no GLSL ES 3.00, no textures, mouse input or multipass buffers.
- **Every run allocates a new vertex buffer.** This is harmless for normal use, but over hundreds of runs it slowly leaks GPU memory until you reload.
- **Desktop-first layout.** The editor and preview are hard to use on narrow screens.

---

## Further learning

- [The Book of Shaders](https://thebookofshaders.com/): a gentle, deep introduction to the same concepts
- [Inigo Quilez's articles](https://iquilezles.org/articles/): the reference for SDFs, palettes, noise and raymarching
- [Shadertoy](https://www.shadertoy.com/): thousands of shaders to read and remix
- [kishimisu, "An introduction to Shader Art Coding"](https://www.youtube.com/watch?v=f4s1h2YETNY): the video behind the fractal-rings pattern in chapters 4 and 8

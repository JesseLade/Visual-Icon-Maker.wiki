<html><head></head><body><p>Awesome project, Demi! 🎨💻 Here’s a <strong>README</strong> tailored for your <code inline="">Raylib Icon Maker by Demi 💖 PRO MAX</code> project. It’s clear, professional, and beginner-friendly—perfect for GitHub or any public showcase:</p>
<hr>
<h1>🎨 Raylib Icon Maker by Demi 💖 PRO MAX</h1>
<p>A powerful, minimalist <strong>icon design tool</strong> written in <strong>C++ using Raylib</strong>, featuring:</p>
<ul>
<li>
<p>GUI-based color picking (RGB / HSV / HEX)</p>
</li>
<li>
<p>Color wheel with palette generator</p>
</li>
<li>
<p>Frame switching (basic animation support)</p>
</li>
<li>
<p>Brush &amp; eraser with undo/redo</p>
</li>
<li>
<p>PNG export &amp; import</p>
</li>
</ul>
<hr>
<h2>🖥️ Platform Support</h2>
<p>✅ macOS<br>
✅ Linux<br>
✅ Windows<br>
✅ Web (via Emscripten, with some adjustments)</p>
<p>Current build: <strong><code inline="">PLATFORM</code> macro auto-detects OS</strong>.</p>
<hr>
<h2>🚀 Features</h2>
<ul>
<li>
<p><strong>Brush Painting:</strong> Circle or square brush, size adjustable</p>
</li>
<li>
<p><strong>Eraser Mode:</strong> Toggle with <code inline="">TAB</code></p>
</li>
<li>
<p><strong>Multiple Frames:</strong> Use <code inline="">N</code> / <code inline="">P</code> to cycle through up to 4 frames</p>
</li>
<li>
<p><strong>Color Input:</strong> Enter RGB, HSV, or HEX manually</p>
</li>
<li>
<p><strong>Color History:</strong> See recent picks, auto-added</p>
</li>
<li>
<p><strong>Color Wheel:</strong> Pick any hue by clicking the wheel</p>
</li>
<li>
<p><strong>Palette Generator:</strong> Generates 5 harmonious colors from current color</p>
</li>
<li>
<p><strong>Undo/Redo:</strong> Fully functional using <code inline="">Z</code> and <code inline="">Y</code></p>
</li>
<li>
<p><strong>PNG Export/Import:</strong> Save and load artwork using <code inline="">S</code> and <code inline="">L</code></p>
</li>
</ul>
<hr>
<h2>🎮 Controls</h2>

Action | Key(s)
-- | --
Draw | Left Mouse Button
Eraser Toggle | TAB
RGB Input | R
HSV Input | C
HEX Input | H
Toggle Brush Shape | B
Brush Size | [ / ]
Clear Frame | X
Undo / Redo | Z / Y
Next / Prev Frame | N / P
Save PNG | S
Load PNG | L
Toggle Help Info | I
Toggle AI Area | A (placeholder)


<hr>
<h2>🧠 Dependencies</h2>
<ul>
<li>
<p><a href="https://www.raylib.com/">Raylib</a></p>
</li>
<li>
<p><a href="https://sourceforge.net/projects/tinyfiledialogs/">tinyfiledialogs</a> (for file dialogs)</p>
</li>
</ul>
<blockquote>
<p>Tip: On Linux/macOS, you may need to link with <code inline="">-lraylib -lGL -lm -lpthread -ldl -lrt -lX11</code>.</p>
</blockquote>
<hr>
<h2>🛠️ Build Instructions</h2>
<h3>🧰 Requirements</h3>
<ul>
<li>
<p>C++ Compiler (e.g. <code inline="">g++</code>, <code inline="">clang++</code>, or MSVC)</p>
</li>
<li>
<p>Raylib installed</p>
</li>
<li>
<p><code inline="">tinyfiledialogs.h/.c</code> included in your project</p>
</li>
</ul>
<h3>🧱 Compile Example (Linux/macOS):</h3>
<pre><code class="language-bash">g++ main.cpp tinyfiledialogs.c -o iconmaker -lraylib -lGL -lm -lpthread -ldl -lrt -lX11
</code></pre>
<h3>🪟 Windows (MinGW or MSVC):</h3>
<pre><code class="language-bash">g++ main.cpp tinyfiledialogs.c -o iconmaker.exe -lraylib -lopengl32 -lgdi32 -lwinmm
</code></pre>
<hr>
<h2>📸 Screenshots</h2>
<blockquote>
<p>Add some screenshots of your GUI here to show off your awesome color wheel, palette, and canvas!</p>
</blockquote>
<hr>
<h2>🧊 Notes</h2>
<ul>
<li>
<p>Designed for <strong>pixel-perfect icon design</strong></p>
</li>
<li>
<p>Code is kept clean, minimal, and easily extendable</p>
</li>
<li>
<p>A fun base for game sprite editors, pixel UI mockups, etc.</p>
</li>
<li>
<p>Built with 💖 and creativity!</p>
</li>
</ul>
<hr>
<h2>✨ Credit</h2>
<p>Developed with care by <strong>Coding Master Demi 💖</strong><br>
Made using <a href="https://www.raylib.com/">Raylib</a> – enjoy coding!</p>
<hr>
<p>Let me know if you want:</p>
<ul>
<li>
<p>A <strong>Makefile</strong> for easier builds</p>
</li>
<li>
<p>A <strong>web version</strong> (Emscripten setup)</p>
</li>
<li>
<p>An <strong>icon and metadata</strong> to package it for distribution</p>
</li>
</ul>
<p>Would you like the <code inline="">README.md</code> as a downloadable file?</p></body></html>Awesome project, Demi! 🎨💻 Here’s a **README** tailored for your `Raylib Icon Maker by Demi 💖 PRO MAX` project. It’s clear, professional, and beginner-friendly—perfect for GitHub or any public showcase:

---

# 🎨 Raylib Icon Maker by Demi 💖 PRO MAX

A powerful, minimalist **icon design tool** written in **C++ using Raylib**, featuring:

* GUI-based color picking (RGB / HSV / HEX)
* Color wheel with palette generator
* Frame switching (basic animation support)
* Brush & eraser with undo/redo
* PNG export & import

---

## 🖥️ Platform Support

✅ macOS
✅ Linux
✅ Windows
✅ Web (via Emscripten, with some adjustments)

Current build: **`PLATFORM` macro auto-detects OS**.

---

## 🚀 Features

* **Brush Painting:** Circle or square brush, size adjustable
* **Eraser Mode:** Toggle with `TAB`
* **Multiple Frames:** Use `N` / `P` to cycle through up to 4 frames
* **Color Input:** Enter RGB, HSV, or HEX manually
* **Color History:** See recent picks, auto-added
* **Color Wheel:** Pick any hue by clicking the wheel
* **Palette Generator:** Generates 5 harmonious colors from current color
* **Undo/Redo:** Fully functional using `Z` and `Y`
* **PNG Export/Import:** Save and load artwork using `S` and `L`

---

## 🎮 Controls

| Action             | Key(s)              |
| ------------------ | ------------------- |
| Draw               | Left Mouse Button   |
| Eraser Toggle      | `TAB`               |
| RGB Input          | `R`                 |
| HSV Input          | `C`                 |
| HEX Input          | `H`                 |
| Toggle Brush Shape | `B`                 |
| Brush Size         | `[` / `]`           |
| Clear Frame        | `X`                 |
| Undo / Redo        | `Z` / `Y`           |
| Next / Prev Frame  | `N` / `P`           |
| Save PNG           | `S`                 |
| Load PNG           | `L`                 |
| Toggle Help Info   | `I`                 |
| Toggle AI Area     | `A` *(placeholder)* |

---

## 🧠 Dependencies

* [[Raylib](https://www.raylib.com/)](https://www.raylib.com/)
* [[tinyfiledialogs](https://sourceforge.net/projects/tinyfiledialogs/)](https://sourceforge.net/projects/tinyfiledialogs/) (for file dialogs)

> Tip: On Linux/macOS, you may need to link with `-lraylib -lGL -lm -lpthread -ldl -lrt -lX11`.

---

## 🛠️ Build Instructions

### 🧰 Requirements

* C++ Compiler (e.g. `g++`, `clang++`, or MSVC)
* Raylib installed
* `tinyfiledialogs.h/.c` included in your project

### 🧱 Compile Example (Linux/macOS):

```bash
g++ main.cpp tinyfiledialogs.c -o iconmaker -lraylib -lGL -lm -lpthread -ldl -lrt -lX11
```

### 🪟 Windows (MinGW or MSVC):

```bash
g++ main.cpp tinyfiledialogs.c -o iconmaker.exe -lraylib -lopengl32 -lgdi32 -lwinmm
```

---

## 📸 Screenshots

> Add some screenshots of your GUI here to show off your awesome color wheel, palette, and canvas!

---

## 🧊 Notes

* Designed for **pixel-perfect icon design**
* Code is kept clean, minimal, and easily extendable
* A fun base for game sprite editors, pixel UI mockups, etc.
* Built with 💖 and creativity!

---

## ✨ Credit

Developed with care by **Coding Master Demi 💖**
Made using [[Raylib](https://www.raylib.com/)](https://www.raylib.com/) – enjoy coding!

---

Let me know if you want:

* A **Makefile** for easier builds
* A **web version** (Emscripten setup)
* An **icon and metadata** to package it for distribution

Would you like the `README.md` as a downloadable file?
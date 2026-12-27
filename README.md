# Manim Skills Repository

[![Skills](https://img.shields.io/badge/Agent_skills-3-3286cf?style=flat-square)](skills/)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)
[![ManimGL](https://img.shields.io/badge/ManimGL-CC_BY--NC--SA_4.0-orange?style=flat-square)](skills/manimgl-best-practices/LICENSE.txt)
![Visitors](https://visitor-badge.laobi.icu/badge?page_id=abhilashpuli98.manim_skill)
![GitHub stars](https://img.shields.io/github/stars/abhilashpuli98/manim_skill?style=flat-square)
![GitHub forks](https://img.shields.io/github/forks/abhilashpuli98/manim_skill?style=flat-square)
![GitHub issues](https://img.shields.io/github/issues/abhilashpuli98/manim_skill?style=flat-square)

> **Quick Start:** Install from GitHub once the repository is published:
> ```bash
> npx skills add abhilashpuli98/manim-skills
> ```

Plan mathematical animations and build scenes with **Manim Community Edition** or **ManimGL** (3Blue1Brown's version). This repository includes agent skills, example scenes, templates and testing tools for both frameworks.

**Maintainer:** [Abhilash Puli](https://github.com/abhilashpuli98) · [Portfolio](https://abhilashpuli98.github.io/) · [Setup guide](GUIDE.md)

## Demo: From a circle to a sine wave

[![A rotating point traces a sine wave over one full turn](assets/demo/SineWave.gif)](assets/demo/SineWave.mp4)

[Watch the 12-second animation (MP4)](assets/demo/SineWave.mp4)

## <img src="assets/guide/books.svg" width="24" height="24" alt=""> About the Two Versions

### Manim Community Edition (`manim`)
- **Repository**: https://github.com/ManimCommunity/manim
- **Focus**: Community-maintained, stable, well-documented
- **Best For**: Production use, educational content, collaborative projects
- **Command**: `manim` CLI
- **Import**: `from manim import *`

### ManimGL (`manimgl`)
- **Repository**: https://github.com/3b1b/manim
- **Focus**: Grant Sanderson's (3Blue1Brown) original version with OpenGL rendering
- **Best For**: Interactive development, 3D scenes, rapid prototyping
- **Command**: `manimgl` CLI
- **Import**: `from manimlib import *`

> **Important**: These are **separate, incompatible** frameworks. Code written for one will not work with the other without modifications.

---

## <img src="assets/guide/rocket.svg" width="24" height="24" alt=""> Installation

### Prerequisites (Both Versions)
1. **Python** - Choose a version supported by the framework release you install.
2. **FFmpeg** - For video encoding
3. **LaTeX** - For mathematical typesetting (TeX Live, MiKTeX, or MacTeX)

#### Install FFmpeg

**macOS:**
```bash
brew install ffmpeg
```

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install ffmpeg
```

**Windows:**
Download from https://ffmpeg.org/download.html and add to PATH

#### Install LaTeX

**macOS:**
```bash
brew install mactex
```

**Ubuntu/Debian:**
```bash
sudo apt install texlive-full
```

**Windows:**
Install MiKTeX from https://miktex.org/download

---

### Installing Manim Community Edition

```bash
# Using pip
pip install manim

# Using uv (recommended for this project)
uv pip install manim

# Verify installation
manim --version
```

**Documentation**: https://docs.manim.community/

---

### Installing ManimGL

```bash
# Using pip
pip install manimgl

# Using uv (recommended for this project)
uv pip install manimgl

# Verify installation
manimgl --version
```

**Additional macOS (ARM) requirement:**
```bash
arch -arm64 brew install pkg-config cairo
```

---

## <img src="assets/guide/link.svg" width="24" height="24" alt=""> Skills.sh Integration

Install individual skills with [skills.sh](https://skills.sh/) from GitHub after publication. For a local checkout, run `npx skills add .` from the repository root.

### Install with npx

```bash
# Plan a video before writing code
npx skills add abhilashpuli98/manim-skills --skill manim-composer

# Install Manim Community Edition best practices
npx skills add abhilashpuli98/manim-skills --skill manimce-best-practices

# Install ManimGL best practices
npx skills add abhilashpuli98/manim-skills --skill manimgl-best-practices

# Or install all three
npx skills add abhilashpuli98/manim-skills --skill manim-composer manimce-best-practices manimgl-best-practices
```

### What are Skills?

Skills are **reusable capabilities for AI coding agents**. Once installed, your AI assistant (like Claude, GitHub Copilot, or Cursor) automatically gains access to:
- Domain-specific best practices
- Working code examples
- Common patterns and anti-patterns
- Framework-specific knowledge

The skills follow the [Agent Skills open standard](https://github.com/anthropics/skills) and work across multiple AI tools.

### When Skills Activate

**[manim-composer](skills/manim-composer/SKILL.md)** - Use to turn an idea into a scene-by-scene plan before writing code.

**[manimce-best-practices](skills/manimce-best-practices/SKILL.md)** - Use when:
- You import `from manim import *`
- You use the `manim` CLI command
- You work with Scene classes, mathematical animations, or LaTeX rendering
- You create educational videos or visual explanations with Manim Community

**[manimgl-best-practices](skills/manimgl-best-practices/SKILL.md)** - Use when:
- You import `from manimlib import *`
- You use the `manimgl` CLI command
- You work with InteractiveScene, 3D rendering, or camera frame control
- You use interactive mode with `.embed()` or `checkpoint_paste()`

---

## <img src="assets/guide/books.svg" width="24" height="24" alt=""> Using This Repository

### Repository Structure

```
manim-skills/
├── skills/
│   ├── manim-composer/             # Scene planning and storyboards
│   ├── manimce-best-practices/     # Manim Community Edition skills
│   │   ├── SKILL.md                # Skill metadata
│   │   └── rules/                  # Individual best practice guides
│   │       ├── animations.md
│   │       ├── scenes.md
│   │       ├── mobjects.md
│   │       └── ...
│   │
│   └── manimgl-best-practices/     # ManimGL skills
│       ├── SKILL.md
│       └── rules/
│           ├── animations.md
│           ├── 3d.md
│           ├── camera.md
│           └── ...
│
└── tests/
    ├── manimce/                    # Tests for Community Edition
    └── manimgl/                    # Tests for ManimGL
```

### What's Inside Each Skill File?

Each `.md` file contains:
- **Best practices** for specific Manim features
- **Working code examples**
- **Common patterns** and use cases
- **Pitfalls to avoid**
- **API differences** between versions

---

## <img src="assets/guide/target.svg" width="24" height="24" alt=""> Quick Start Examples

### Manim Community Edition

```python
from manim import *

class BasicExample(Scene):
    def construct(self):
        circle = Circle()
        circle.set_fill(BLUE, opacity=0.5)
        circle.set_stroke(BLUE_E, width=4)

        self.play(Create(circle))
        self.wait()
```

**Run it:**
```bash
manim -pql scene.py BasicExample
# -p: preview after rendering
# -q: quality (l=low, m=medium, h=high)
```

### ManimGL

```python
from manimlib import *

class BasicExample(InteractiveScene):
    def construct(self):
        circle = Circle()
        circle.set_fill(BLUE, opacity=0.5)
        circle.set_stroke(BLUE_E, width=4)

        self.play(ShowCreation(circle))
        self.wait()
```

**Run it:**
```bash
manimgl scene.py BasicExample --write_file
# --write_file: save video output
# -s: skip to last frame
# -w: write file without opening
```

---

## <img src="assets/guide/test-tube.svg" width="24" height="24" alt=""> Running Tests

Use the [test runner](tests/README.md) for the framework you installed. Run commands from GitHub after publication. For a local checkout, run `npx skills add .` from the repository root.

### Test Manim Community Edition Skills

```bash
# Test all files
uv run python tests/manimce/test_all_skills.py

# Test specific file
uv run python tests/manimce/test_all_skills.py animations.md

# Run with multiple workers (faster)
uv run python tests/manimce/test_all_skills.py -j 4
```

### Test ManimGL Skills

```bash
# Test all files
uv run python tests/manimgl/test_all_skills.py

# Test specific file
uv run python tests/manimgl/test_all_skills.py 3d.md

# Run with multiple workers (use caution - can cause OOM)
uv run python tests/manimgl/test_all_skills.py -j 4
```

> **Note**: Parallel testing with many workers can cause out-of-memory errors. Use 4-6 workers max, or test files individually.

---

## <img src="assets/guide/search.svg" width="24" height="24" alt=""> Key Differences Between Versions

| Feature | Manim Community | ManimGL |
|---------|----------------|---------|
| **Import** | `from manim import *` | `from manimlib import *` |
| **CLI Command** | `manim` | `manimgl` |
| **Scene Base Class** | `Scene`, `MovingCameraScene` | `Scene`, `InteractiveScene` |
| **Creation Animation** | `Create()` | `ShowCreation()` |
| **Text Class** | `Text()`, `MathTex()` | `Text()`, `Tex()` |
| **3D Rendering** | Limited | Full OpenGL support |
| **Interactive Mode** | No | Yes (`-se` flag, `.embed()`) |
| **Camera Control** | `MovingCameraScene` | `self.camera.frame` |
| **Configuration** | Python config | YAML files |
| **Color Constants** | Same | Same + variations (e.g., `BLUE_A`, `BLUE_E`) |

---

## <img src="assets/guide/books.svg" width="24" height="24" alt=""> Exploring Skills

### For Manim Community Edition:
Start with these guides in `skills/manimce-best-practices/rules/`:
1. **scenes.md** - Scene structure and lifecycle
2. **animations.md** - Basic animation patterns
3. **mobjects.md** - Creating and manipulating objects
4. **colors.md** - Color systems and styling
5. **text.md** - Text and LaTeX rendering

### For ManimGL:
Start with these guides in `skills/manimgl-best-practices/rules/`:
1. **scenes.md** - Scene types and InteractiveScene
2. **animations.md** - Animation fundamentals
3. **camera.md** - Camera movement and 3D orientation
4. **3d.md** - 3D object creation and rendering
5. **interactive.md** - Interactive development workflow

---

## <img src="assets/guide/collaboration.svg" width="24" height="24" alt=""> Contributing

Found an issue with an example? Want to add a new best practice?

1. Ensure your code example works with the target Manim version
2. Add it to the appropriate skill file
3. Run the tests to verify: `uv run python tests/<version>/test_all_skills.py <filename>`
4. Submit a pull request

---

## License

This repository uses the [MIT License](LICENSE), except for the
[ManimGL skill](skills/manimgl-best-practices/LICENSE.txt), which is licensed
under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).

---

## <img src="assets/guide/link.svg" width="24" height="24" alt=""> Resources

### Manim Community Edition
- **Documentation**: https://docs.manim.community/
- **Discord**: https://www.manim.community/discord/
- **GitHub**: https://github.com/ManimCommunity/manim

### ManimGL
- **Documentation**: https://3b1b.github.io/manim/
- **GitHub**: https://github.com/3b1b/manim
- **Tutorial Videos**: Grant's YouTube channel

### General
- **3Blue1Brown**: https://www.youtube.com/@3blue1brown
- **Manim Community**: https://www.manim.community/

---

## <img src="assets/guide/warning.svg" width="24" height="24" alt=""> Troubleshooting

### Common Issues

**"Command not found: manim/manimgl"**
- Verify installation: `pip list | grep manim`
- Check PATH configuration
- Try: `python -m manim` or `python -m manimlib`

**LaTeX errors**
- Install full LaTeX distribution (not basic)
- ManimCE: Try `manim --tex_template <template>` with different templates
- ManimGL: Check `custom_defaults.yml` for LaTeX configuration

**Video won't play**
- Install media codecs for your OS
- Try different quality settings (`-ql`, `-qm`, `-qh`)
- Check FFmpeg installation: `ffmpeg -version`

**Out of Memory (parallel tests)**
- Reduce worker count: `-j 2` or `-j 4`
- Test files individually
- Close other applications

**Import errors / wrong version**
- Check you're importing the right version:
  - `from manim import *` → Manim Community
  - `from manimlib import *` → ManimGL
- Uninstall conflicting versions: `pip uninstall manim manimgl manimlib`
- Reinstall the version you need

---

## <img src="assets/guide/thanks.svg" width="24" height="24" alt=""> Acknowledgments

This repository exists thanks to the incredible work of:

### Grant Sanderson (3Blue1Brown)
Creator of the original **Manim** animation engine and the **3Blue1Brown** YouTube channel. Grant's pioneering work in mathematical visualization has inspired millions of learners worldwide and created an entirely new paradigm for explaining complex concepts through programmatic animation. His commitment to open-source education and visual storytelling has fundamentally changed how mathematics is taught and understood.

**Website**: https://www.3blue1brown.com/
**YouTube**: https://www.youtube.com/@3blue1brown
**Manim (ManimGL)**: https://github.com/3b1b/manim

### The Manim Community
The dedicated team and contributors who maintain **Manim Community Edition**, ensuring the framework remains accessible, well-documented, and actively developed. Their tireless efforts in creating comprehensive documentation, managing community support, and continuously improving the codebase have made mathematical animation accessible to educators, students, and creators everywhere.

**Website**: https://www.manim.community/
**GitHub**: https://github.com/ManimCommunity/manim
**Discord**: https://www.manim.community/discord/

---

### Standing on the Shoulders of Giants

Both frameworks represent countless hours of development, documentation, community support, and creative problem-solving. This repository simply aims to organize and share knowledge about these powerful tools. All credit for the underlying technology goes to Grant Sanderson and the Manim Community contributors.

Thank you for making mathematical beauty programmable and accessible to all. <img src="assets/guide/graduation.svg" width="18" height="18" alt=""><img src="assets/guide/sparkles.svg" width="18" height="18" alt="">
#   m a n i m _ s k i l l  
 
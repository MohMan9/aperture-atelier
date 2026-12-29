<h1 align="center">Aperture Atelier</h1>

[![Stars](https://img.shields.io/github/stars/MohMan9/aperture-atelier?style=social)](https://github.com/MohMan9/aperture-atelier) [![Last commit](https://img.shields.io/github/last-commit/MohMan9/aperture-atelier)](https://github.com/MohMan9/aperture-atelier/commits) [![Issues](https://img.shields.io/github/issues/MohMan9/aperture-atelier)](https://github.com/MohMan9/aperture-atelier/issues) [![Top language](https://img.shields.io/github/languages/top/MohMan9/aperture-atelier)](https://github.com/MohMan9/aperture-atelier)

<p align="center">An agent skill for cinematic image generation, storyboards, AI directing, and video-prompt planning, with an offline HTML workspace.</p>

<p align="center"><img src="assets/fantasy-brand/fantasy-logo.png" alt="FANTASY logo" width="160"></p>

## Introduction

Aperture Atelier is a mirror of the **CINEMA DNA** Agent Skill (installed name `cinema-dna-21x9x3`). It turns a story, a character, a scene, or a reference image into cinematic stills, one-, three- or nine-shot storyboards, and complete Chinese video prompts. Composition, camera position, light, color, film texture, and shot continuity are handled in one planning flow.

The skill handles creative decisions, prompt writing, and generation orchestration. Actual image or video output comes from whatever image or video backend your environment provides. The skill itself ships no models, API keys, or video generation service.

## Table of Contents

- [What it does](#what-it-does)
- [Features](#features)
- [Output modes](#output-modes)
- [Quick start / Installation](#quick-start--installation)
- [Usage](#usage)
- [Video prompt format](#video-prompt-format)
- [HTML workspace](#html-workspace)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## What it does

Cinematic framing comes from a concrete decision: why the camera stands where it does, and why this moment deserves to be seen. The skill turns that decision into a shot plan:

- what the characters are doing and how the space constrains them
- what information the viewer sees first
- what the next shot changes

Grain, shallow depth of field, and color grading support those relationships. The skill can also produce only a shot plan and prompts, without generating any media.

Video prompts are delivered in Chinese by default. The upstream documentation names Seedance 2.5 as the primary target; other backends should be adapted to their actual capabilities.

## Features

| Capability | What the repository provides |
| --- | --- |
| Cinematic stills | Key frames designed per shot, generated through the available image backend |
| Storyboards | Single frame, three-shot triptych, or nine-shot board with independent source images |
| Director planning | Camera position, shot size, blocking, camera path, and shot-to-shot connection |
| Video prompts | Complete Chinese prompt bodies with a fixed nine-section structure |
| Continuity | Story state, asset space, and style-reference rules in `references/` |
| Look design | Light, color, grain, and texture described as visual design; no LUT or filter engine is included |
| HTML workspace | Offline page for viewing shots, reference roles, and copying prompts, with TXT download |
| Prompt checker | `scripts/check_prompt_template.py` checks structure and language only, not video quality |
| Storyboard rehearsal | `分镜预演台/` contains an HTML rehearsal tool (marked Beta in the upstream docs) |
| Jimeng variant | `jimeng/` contains a separate skill package with its own README |

## Output modes

| Mode | Best for | Delivered as |
| --- | --- | --- |
| Single frame | One visual direction or key moment | 1 widescreen image |
| Triptych | Three information changes within one event | 3 independent shots + 1 vertical triptych |
| Nine-shot | A continuous action or short scene | 9 shots + 3 triptychs + 1 3×3 overview |

The default is a triptych when no count is given. Nine-shot is used only when requested. Explicit counts and delivery formats from the user take priority.

The repository name refers to a widescreen direction. The current shot prompts target about 2.39:1 by default; an exact 21:9 ratio should be specified directly when needed.

## Quick start / Installation

Requirements that are documented in the tree:

- An AI agent or tool that loads Agent Skills (the upstream names Claude Code and Codex in its topics)
- Python 3 for the build and checker scripts
- Pillow, for the nine-shot compositing backend (`scripts/requirements-storyboard.txt`)
- An image or video backend available in your own environment, if you want media generated

Clone the repository:

```bash
git clone https://github.com/MohMan9/aperture-atelier.git
cd aperture-atelier
```

Install Python dependencies for the compositing scripts:

```bash
pip install -r scripts/requirements-storyboard.txt
```

Install the skill with the skills CLI. The skill name is `cinema-dna-21x9x3`:

```bash
npx skills add MohMan9/aperture-atelier --skill cinema-dna-21x9x3
```

After installation, invoke the skill from your assistant:

```text
使用 $cinema-dna-21x9x3。
把“清晨，一位旅人隔着车窗看见即将离开的家乡”设计成三个连续电影镜头。
先给完整中文提示词，写清导演构图、运镜、光线、胶片质感与镜头衔接。
```

## Usage

Describe the story, the event happening, and the most important limits. Examples from the upstream docs:

**Triptych:**

```text
使用 $cinema-dna-21x9x3。
清晨的老公寓，一家人已经开始吃饭，一个人却迟迟没有入座。
生成三个连续镜头，暖色自然光，人物始终在做事。
三个镜头要有不同的观看位置，保留独立源图，再拼成纵向三联。
```

**Prompts only, no images:**

```text
使用 $cinema-dna-21x9x3。
设计一组雨中赛车的三联镜头，强调速度、视线阻挡和赛场压力。
只给精简的中文镜头说明与完整中文提示词，不生成图片。
```

**Repair one failed shot:**

```text
第 5 镜的人物服装和第 1 镜不一致。
只修第 5 镜，保留它原有的剧情功能、动作、机位和光线。
其他镜头不重做，替换完成后重新拼版。
```

**Compositing a nine-shot board from existing images** uses the Python backend. The step-by-step guide is in [九镜拼版使用说明](references/九镜拼版使用说明.md). The PowerShell entry point `scripts/compose-nine-shot-storyboard.ps1` is kept for Windows.

**Generating the workspace from an existing delivery manifest:**

```bash
python scripts/build_prompt_html.py 任务目录/交付清单.json
```

The manifest format and path rules are described in [references/delivery-contract.md](references/delivery-contract.md).

## Video prompt format

Each segment gets one filled Chinese prompt body in these nine sections, in order:

1. 片段任务 (segment task)
2. 素材绑定 (asset binding)
3. 场景与起始状态 (scene and starting state)
4. 分镜时间轴 (shot timeline)
5. 摄影机与焦点 (camera and focus)
6. 表演与物理反馈 (performance and physical feedback)
7. 光线与画风 (light and style)
8. 声音与台词 (sound and dialogue)
9. 结束状态与限制 (end state and limits)

The number of shots, generation segments, and duration are decided by the story, not by the nine-section count.

Reference material:

- [Blank prompt template](assets/提示词模板/完整视频提示词模板.txt), for writing; not a final deliverable
- [Full multi-shot example](examples/工作台示例/完整视频提示词.txt)
- [Full single-shot example](examples/中文提示词示例/檐下递灯.txt)
- [Format and source notes](references/中文固定模板规范.md)
- [Structure checker](scripts/check_prompt_template.py)

The workspace rejects missing, empty, or leftover-placeholder sections, and English body text, by default. A manifest can opt into a free format with `"prompt_format": "自由格式"` for a specific segment.

## HTML workspace

Open `分镜与提示词.html` (or the example at `examples/分镜与提示词.html`) in a browser. It shows the storyboard, shot numbers, reference roles, and the full prompt on one page, with copy and TXT download buttons. The page does not depend on a CDN. It does not generate or submit videos. A video player appears only when a real video file exists.

Template and examples:

- [HTML template source](assets/prompt-workspace/template.html)
- [Example data manifest](examples/工作台示例.json)
- [Chinese usage notes](工作台使用说明.txt)

Share the complete task directory, not the HTML file alone, because the images, TXT files, and videos use relative paths.

## Project structure

Top-level layout, as tracked in this repository:

```text
aperture-atelier/
├── SKILL.md                 # Skill rules (main entry for the agent)
├── README_EN.md             # English guide from upstream
├── agents/openai.yaml       # Agent configuration
├── assets/                  # Logo, templates, rehearsal tool source, prompt template
├── cases/                   # Racing short-film case study
├── examples/                # Triptych images, prompt examples, workspace example
├── jimeng/                  # Jimeng variant of the skill
├── references/              # Specifications: workflow, continuity, prompt writing, testing
├── scripts/                 # Build, checker, and compositing scripts with tests
├── tests/regression-cases.txt
├── 分镜预演台/              # Storyboard rehearsal tool (Beta)
└── .github/workflows/       # CI workflow
```

## Development

Scripts are in `scripts/` and use Python. The main ones are:

- `scripts/build_prompt_html.py`: builds the HTML workspace from a manifest
- `scripts/build_rehearsal_html.py`: builds the rehearsal HTML
- `scripts/check_plan.py`: checks a plan
- `scripts/check_prompt_template.py`: checks prompt structure and language
- `scripts/compose_nine_shot_storyboard.py`: nine-shot compositing (Pillow)

Test files are `scripts/test_*.py`, with regression cases in `tests/regression-cases.txt`. The upstream README does not document a test runner. One option is:

```bash
python -m pytest scripts/
```

Read [references/testing.md](references/testing.md) for the testing notes in the repository.

## Contributing

Fork the repository, make a branch, and open a pull request:

```bash
git clone https://github.com/MohMan9/aperture-atelier.git
cd aperture-atelier
git checkout -b feature/your-change
# edit files
git add -A
git commit -m "Describe your change"
git push origin feature/

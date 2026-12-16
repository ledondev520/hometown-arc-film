# 家乡圆弧宣传片 · `hometown-arc-film`（含《中国·福州》完整作品）

本仓库收录 **家乡圆弧宣传片完整能力（两个 Agent Skills）** 与首支跑通作品 **《中国·福州 · 山海入怀，有福之州》**（20.08 秒 · 25 fps · 502 帧 · 37 镜 · 带配乐与逐字墨晕标题）。

<p align="center">
  <img src="works/fuzhou/out/v2_031.jpg" width="49%" alt="中国·福州 开场古榕印章">
  <img src="works/fuzhou/out/v2_460.jpg" width="49%" alt="结尾 有福之州">
</p>

- 成片预览（1080p · 25fps · 20.08s）：[`works/fuzhou/out/fuzhou_1080p.mp4`](works/fuzhou/out/fuzhou_1080p.mp4)
- 38 镜渲染总览：[`works/fuzhou/out/rendered_38_shots_check.jpg`](works/fuzhou/out/rendered_38_shots_check.jpg)
- 37 镜静帧分镜：[`works/fuzhou/storyboard.jpg`](works/fuzhou/storyboard.jpg)
- 图/动提示词（兼容 Google Flow / 可灵 / 即梦）：[`works/fuzhou/prompts/prompts.md`](works/fuzhou/prompts/prompts.md)
- 发布文案与 37 镜答案清单：[`works/fuzhou/publishing.md`](works/fuzhou/publishing.md)

## 仓库结构

```text
skills/
  hometown-arc-film/        主技能（选题、提示词生成、代码动效、逐帧渲染、发布文案）
  circular-world-film/      依赖技能（锁定 502 帧时间表 timeline.json 与原参考配乐）
works/
  fuzhou/                   《中国·福州》完整配置、37 张原始静帧、提示词、成片与发布文案
```

## 快速复用（新城市 / 复现福州）

### 1. 安装两个技能到本机 Agent

```sh
mkdir -p ~/.agents/skills
cp -R skills/hometown-arc-film skills/circular-world-film ~/.agents/skills/
```

### 2. 安装 Python 依赖（另需本机 `ffmpeg` / `ffprobe`）

```sh
uv venv .venv && uv pip install --python .venv/bin/python -r skills/hometown-arc-film/requirements.txt
```

### 3. 一键复现《中国·福州》（从 37 张静帧重新渲染）

```sh
# 1) 静帧 → 37 段代码动效视频（clips/ 默认被 .gitignore 忽略，按需生成）
.venv/bin/python skills/hometown-arc-film/scripts/stills_to_clips.py --project works/fuzhou --width 1920

# 2) 渲染成片（25fps · 502 帧 · 20.08s）
.venv/bin/python skills/hometown-arc-film/scripts/render_film.py \
  --project works/fuzhou \
  --cwf skills/circular-world-film \
  --out works/fuzhou/out/fuzhou_1080p.mp4 \
  --width 1920
```

> 如需升级为真图生视频，使用 [`works/fuzhou/prompts/prompts.md`](works/fuzhou/prompts/prompts.md) 在 Google Flow（Omni）/ 可灵 / 即梦生成 `scene01.mp4`–`scene37.mp4` 放入 `works/fuzhou/clips/` 后直接跑第 2 步即可。

## 来源与致谢

- `skills/hometown-arc-film` 来自 [luvio-arlan/hometown-arc-film](https://github.com/luvio-arlan/hometown-arc-film)（MIT 协议，保留原 `LICENSE` 与吉林范例，未纳入上游 30MB 吉林预览视频以精简仓库）。
- `skills/circular-world-film` 来自 [Kevin-730325/Opus5.5-Promo-skill](https://github.com/Kevin-730325/Opus5.5-Promo-skill)。其中内置参考配乐 `reference-score.m4a` 为第三方音频，商用或公开发布前请替换为自有授权音乐。

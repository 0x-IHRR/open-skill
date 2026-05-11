---
name: video-smart-subtitles
description: 为中文视频自动生成炫酷字幕。本地语音识别(mlx-whisper) → AI校对+关键词标注 → ASS三级样式字幕 → 背景音乐混入 → 硬字幕烧录输出成品MP4。触发词：加字幕、视频字幕、生成字幕、字幕版、炫酷字幕、智能字幕。
---

# 视频智能字幕

给中文视频一键生成带关键词高亮、英文翻译、背景音乐的成品双语字幕视频。

## 整体流程

```
原始视频 → 语音识别 → AI校对+标注+英文翻译 → 双语ASS字幕 → ffmpeg烧录 → 成品视频
               ↘ 背景音乐(循环) ↗
```

## Step 0: 环境检查（每次执行前必须运行）

逐项检测，已有则跳过，缺失则安装：

```bash
# 1. mlx-whisper（本地语音识别，Apple Silicon GPU加速）
python3 -c "import mlx_whisper; print('OK')" 2>/dev/null || pip install mlx-whisper

# 2. Whisper 模型（1.5GB，自动下载）
# 模型目录：~/.huggingface/hub/models--mlx-community--whisper-large-v3-turbo/
# 检查目录是否存在即可（不要用 glob 匹配内部文件，路径格式可能变）
ls -d ~/.huggingface/hub/models--mlx-community--whisper-large-v3-turbo/ 2>/dev/null && echo "Whisper model OK" || echo "Model not found (will auto-download on first run)"

# 3. conda ffmpeg（带 libass，支持 ASS 字幕烧录）
# ⚠️ brew 的 ffmpeg 是预编译版，不含 libass，不能烧字幕！必须用 conda 版
CONDA_FFMPEG=$(conda run --name base which ffmpeg 2>/dev/null | head -1)
if [ -z "$CONDA_FFMPEG" ]; then
  conda install -n base -c conda-forge ffmpeg
fi
# 验证 libass 支持（注意 grep pattern 不要用 "^ ass"，空格会误判，用 grep " ass" 即可）
"$CONDA_FFMPEG" -filters 2>/dev/null | grep -q " ass" && echo "libass OK" || echo "ERROR: ffmpeg lacks libass"

# 4. yt-dlp（下载背景音乐）
which yt-dlp 2>/dev/null || pip install yt-dlp

# 5. Python PIL/Pillow（帧分析用，可选）
python3 -c "from PIL import Image; print('OK')" 2>/dev/null || pip install Pillow
```

**关键变量**（检测后记住，后续步骤复用）：
- `CONDA_FFMPEG`：conda ffmpeg 的绝对路径（如 `/opt/miniconda3/bin/ffmpeg`）
- `WHISPER_MODEL`：`mlx-community/whisper-large-v3-turbo`

## Step 1: 语音识别

```python
import mlx_whisper, json, sys

video_path = sys.argv[1]  # 用户提供的视频路径
result = mlx_whisper.transcribe(
    video_path,
    path_or_hf_repo='mlx-community/whisper-large-v3-turbo',
    word_timestamps=True,
    language='zh'  # 强制中文，避免误识别为其他语言
)

segments = []
for seg in result['segments']:
    segments.append({
        'start': seg['start'],
        'end': seg['end'],
        'text': seg['text'].strip()
    })

output_path = '/tmp/subs_raw.json'  # 或用户指定的工作目录

# 清理空段（Whisper 常在末尾生成大量空文本段）
segments = [s for s in segments if s['text'].strip()]

with open(output_path, 'w') as f:
    json.dump(segments, f, ensure_ascii=False, indent=2)

print(f"识别完成: {len(segments)} 条字幕")
```

**耗时参考**：15分钟视频，Apple M4 约 3 分钟。

## Step 2: AI 校对 + 关键词标注 + 英文翻译

读取 `subs_raw.json`，逐段检查、翻译并输出 `subs_final.ass`。

### 校对规则

1. **同音字/近音字纠错**：语音识别常见错误模式
   - "损失业务" → "损失厌恶"
   - "次力测验" → "智力测验"
   - "Macanon" → "Markdown"
   - "pront" → "prompt"
   - "无语引烟" → "无语凝噎"
   - "独立可人" → "独立人格"
   - 英文单词识别错误（技术术语、产品名称）
2. **不通顺句段修正**：上下文推断正确含义
3. **保留说话者的原始表达**：只改错别字，不改措辞和语气

### 标注规则

分三级样式，用 ASS 内联标签实现：

| 层级 | ASS标签 | 视觉效果 | 使用场景 | 预计占比 |
|------|---------|----------|----------|----------|
| 普通 | 无额外标签 | 白色 42pt | 正常叙述 | ~60% |
| 关键词 | `{\c&H00FFFF&\b1\fs48}...{\c&HFFFFFF&\b0\fs42}` | 青色 48pt 加粗 | 句中重点词、专业术语、核心概念 | ~35% |
| 金句 | `{\c&H0080FF&\b1\fs56}...{\c&HFFFFFF&\b0\fs42}` | 橙色 56pt 加粗 | 全句核心观点、金句、结论 | ~5% |

**标注判断标准**：
- **关键词（青色）**：反复出现的概念、转折词、数字、专有名词、强调语气
- **金句（橙色）**：视频的核心论点、总结性语句、反问/感叹、"金句感"的句子
- **不标注**：过渡句、语气词、重复表述、铺垫内容

**标注密度**：目标约 60% 的字幕行至少含一处标注。不要只标少量，也不要过度标注。

### ASS 字幕文件模板（双语：上中下英）

```ass
[Script Info]
Title: {视频标题}
ScriptType: v4.00+
PlayResX: 1280
PlayResY: 720
WrapStyle: 0
ScaledBorderAndShadow: yes

[V4+ Styles]
Format: Name, Fontname, Fontsize, PrimaryColour, SecondaryColour, OutlineColour, BackColour, Bold, Italic, Underline, StrikeOut, ScaleX, ScaleY, Spacing, Angle, BorderStyle, Outline, Shadow, Alignment, MarginL, MarginR, MarginV, Encoding
Style: Chinese,PingFang SC,42,&H00FFFFFF,&H000000FF,&H00000000,&H80000000,0,0,0,0,100,100,0,0,1,3,1.5,2,30,30,85,1
Style: English,PingFang SC,30,&H00BBBBBB,&H000000FF,&H00000000,&H80000000,0,1,0,0,100,100,0,0,1,2,1,2,30,30,40,1

[Events]
Format: Layer, Start, End, Style, Name, MarginL, MarginR, MarginV, Effect, Text
```

**样式参数说明**：
- **Chinese 样式**：白色 42pt，距底部 85px（MarginV=85），紧贴英文上方
- **English 样式**：灰色 30pt 斜体，距底部 40px（MarginV=40），贴近屏幕底部
- `Outline`：黑色描边+阴影，确保任何背景可读
- `Alignment=2`：底部居中
- 两个样式用相同的 Alignment=2 但不同 MarginV，实现"上中下英"布局

**时间格式**：`H:MM:SS.cc`（百分之一秒），如 `0:01:23.45`

**双语字幕写法**：每段中文和英文用相同时间戳、不同 Style，成对出现：

```ass
; 普通文本 - 中文
Dialogue: 0,0:00:04.87,0:00:07.16,Chinese,,0,0,0,,我刚刚看完一篇公众号文章
; 普通文本 - 英文翻译
Dialogue: 0,0:00:04.87,0:00:07.16,English,,0,0,0,,I just read an article on WeChat

; 行内关键词（青色48pt加粗，结束后切回白色42pt）
Dialogue: 0,0:00:08.09,0:00:11.80,Chinese,,0,0,0,,讲的是怎么用{\c&H00FFFF&\b1\fs48}自己一半的时间{\c&HFFFFFF&\b0\fs42}
Dialogue: 0,0:00:08.09,0:00:11.80,English,,0,0,0,,It's about how to use half your time

; 整行金句（橙色56pt加粗）
Dialogue: 0,0:01:40.59,0:01:43.35,Chinese,,0,0,0,,{\c&H0080FF&\b1\fs56}我正在变好的感觉{\c&HFFFFFF&\b0\fs42}
Dialogue: 0,0:01:40.59,0:01:43.35,English,,0,0,0,,The feeling that I'm getting better
```

**英文翻译原则**：
- 口语化、自然流畅，不要直译
- 保持中文的语气和节奏感
- 金句翻译要有力度，不只是意思对
- 用词简洁，英文行不要太长（30pt 字号空间有限）

> **颜色编码**：ASS 用 BGR 格式（不是 RGB）。`&H00FFFFFF`=白色，`&H00BBBBBB`=灰色，`&H00FFFF`=青色，`&H0080FF`=橙色。

## Step 3: 背景音乐（可选）

询问用户是否需要背景音乐。如需要：

1. **搜索免费无版权音乐**：用 yt-dlp 从 YouTube 下载
2. **音乐风格建议**：知识类/演讲类视频适合轻柔钢琴曲、环境音乐
3. **音量控制**：背景音乐设为原声的 10-20%（推荐 15%）

```bash
# 下载示例
yt-dlp -x --audio-format mp3 -o "/tmp/bg_music.mp3" '<youtube-url>'
```

> **音乐来源推荐**：YouTube Audio Library、Pixabay Music、Free Music Archive。搜索关键词 "free no copyright piano/calm/ambient"。

### 音乐循环（当音乐短于视频时）

背景音乐经常比视频短。用 `-stream_loop -1` 循环拼接覆盖全长：

```bash
# 获取视频时长
VIDEO_DUR=$($CONDA_FFMPEG -v error -show_entries format=duration -of csv=p=0 "输入视频.mp4")

# 循环音乐到视频时长
$CONDA_FFMPEG -stream_loop -1 -i /tmp/bg_music.mp3 -t "$VIDEO_DUR" -c:a libmp3lame -b:a 128k -y /tmp/bg_music_looped.mp3
```

然后在 Step 4 渲染时用 `bg_music_looped.mp3` 代替原始音乐文件。

## Step 4: 渲染成品视频

### 仅字幕版

```bash
$CONDA_FFMPEG -i "输入视频.mp4" \
  -vf "ass=/tmp/subs_final.ass" \
  -c:v h264_videotoolbox -b:v 8M \
  -c:a copy \
  -y "输出_字幕版.mp4"
```

### 字幕 + 背景音乐版

```bash
$CONDA_FFMPEG -i "输入视频.mp4" \
  -i /tmp/bg_music.mp3 \
  -filter_complex "\
    [0:v]ass=/tmp/subs_final.ass[vout];\
    [0:a][1:a]amix=inputs=2:duration=longest:dropout_transition=2:weights=1 0.15[amix]" \
  -map "[vout]" -map "[amix]" \
  -c:v h264_videotoolbox -b:v 8M \
  -c:a aac -b:a 192k \
  -y "输出_炫酷字幕版.mp4"
```

**参数解释**：
- `h264_videotoolbox`：macOS 硬件编码，15分钟视频约 60 秒
- `-b:v 8M`：8Mbps 码率，平衡画质和文件大小
- `amix weights=1 0.15`：原声 100%，背景音乐 15%
- `-c:a copy`（纯字幕版）vs `-c:a aac -b:a 192k`（混音版）：混音需要重编码音频

### 渲染耗时参考

| 视频时长 | Apple M4 渲染时间 |
|----------|-------------------|
| 5 分钟 | ~20 秒 |
| 15 分钟 | ~60 秒 |
| 60 分钟 | ~4 分钟 |

## Step 4.5: 标题卡 + 水印

在渲染好的成品视频上叠加标题卡和水印。使用 ffmpeg `drawtext` 滤镜直接渲染文字。

> **不要用 PNG overlay**：stealth-browser 截图的 PNG 背景不透明，叠加会盖住视频画面。drawtext 直接在帧上渲染文字，无 alpha 通道问题。

### 效果

- **0-5秒**：顶部居中显示视频标题（70pt 白色）+ 副标题（26pt 半透明）
- **5秒后**：标题和副标题消失
- **全程**：左上角显示水印（20pt 淡色）

### 字体

macOS 自带中文字体路径：

```
/System/Library/Fonts/STHeiti Medium.ttc
```

> PingFang SC 是系统字体但 `.ttc` 文件路径不确定，用华文黑体（STHeiti）更可靠。

### 命令模板

在 Step 4 渲染的成品视频基础上叠加：

```bash
$CONDA_FFMPEG -i "Step4成品.mp4" \
  -vf "drawtext=fontfile='/System/Library/Fonts/STHeiti Medium.ttc':text='{标题}':fontsize=70:fontcolor=white:borderw=4:bordercolor=black@0.8:x=(w-text_w)/2:y=50:enable='between(t\,0\,5)',drawtext=fontfile='/System/Library/Fonts/STHeiti Medium.ttc':text='{副标题}':fontsize=26:fontcolor=white@0.5:borderw=2:bordercolor=black@0.5:x=(w-text_w)/2:y=140:enable='between(t\,0\,5)',drawtext=fontfile='/System/Library/Fonts/STHeiti Medium.ttc':text='{水印}':fontsize=20:fontcolor=white@0.35:borderw=1:bordercolor=black@0.3:x=40:y=40" \
  -c:v h264_videotoolbox -b:v 8M -c:a copy \
  -y "最终成品.mp4"
```

**参数说明**：
- `enable='between(t\,0\,5)'`：标题仅在 0-5 秒显示
- `enable='between(t\,0\,5)'`：副标题同样 0-5 秒
- 水印无 `enable`，全程显示
- `fontcolor=white@0.35`：水印 35% 透明度，若隐若现
- `borderw=4:bordercolor=black@0.8`：标题描边，确保任何背景可读
- 标题位置 `y=50` 在顶部，不挡人脸；水印 `x=40:y=40` 在左上角

> **水印文字**：询问用户想用什么文字作为水印（如笔名、频道名）。

## Step 5: 封面图 + 分享卡片 + 宣传文案

视频渲染完成后，自动生成本步骤的视觉素材和文案。

### 封面图（1280x720）

用 HTML + CSS 设计，通过 stealth-browser 截图导出 PNG。保存到视频同目录。

```bash
# 启动 headless 浏览器，视口设为封面尺寸
spawn_browser(headless=true, viewport_width=1280, viewport_height=720)
navigate(url="file:///tmp/cover.html")
take_screenshot(file_path="{视频目录}/{视频标题}_封面.png")
close_instance()
```

**封面设计要素**：
- 深色渐变背景（黑 → 深蓝），带微弱橙色/青色光晕
- 大标题居中，白色加粗，粗字间距
- 核心金句放标题下方，关键词用橙色高亮
- 分隔线用橙色渐变

### 分享卡片（1080x1080）

适合微信/小红书等正方形平台。保存到视频同目录。

```bash
# 视口设为 1080x1080
spawn_browser(headless=true, viewport_width=1080, viewport_height=1080)
navigate(url="file:///tmp/card.html")
take_screenshot(file_path="{视频目录}/{视频标题}_分享卡片.png")
close_instance()
```

**分享卡片设计要素**：
- 同样的深色渐变背景
- 顶部标签（如"深夜随笔"），半透明边框
- 标题居中，分两行
- 精选语录框（半透明背景 + 细边框），关键词用橙色/青色高亮
- 底部英文装饰文字

### HTML 模板

封面和卡片各一个 HTML 文件，写在 `/tmp/` 下。关键 CSS：

- `font-family: "PingFang SC", sans-serif` — 中文优先
- `body` 固定宽高，`overflow: hidden` — 精确尺寸
- 渐变背景：`linear-gradient(135deg, #0a0a0a, #1a1a2e, #16213e, #0f3460)`
- 高亮色：橙色 `#ff6b35`（金句/重点），青色 `#00e5e5`（概念/转折）
- 径向光晕：`radial-gradient` + 低透明度，营造氛围感

> **工具选择**：用 stealth-browser-mcp 而不是 Playwright，因为 stealth-browser 支持 `file://` 协议，Playwright 不支持。

### 宣传文案（直接输出到对话窗口，不保存文件）

根据视频内容自动生成以下文案，直接在对话窗口输出：

1. **朋友圈短版**：提取视频最打动人的金句，3-5 行，适合直接复制发朋友圈
2. **抖音/视频号标题**（3 个备选）：用疑问句或反转句式，引发好奇心
3. **标签**：5-8 个相关话题标签

**文案风格**：
- 口语化、有情感张力，不要书面腔
- 金句直接引用视频原文，不要改写
- 标题要有"刷到会想点进来"的吸引力

## 踩坑记录

| 坑 | 原因 | 解决方案 |
|---|---|---|
| brew ffmpeg 报 Unknown filter 'ass' | brew 预编译版不含 libass | 必须用 conda ffmpeg |
| `amix=inputs=2:duration_longest` 报错 | 新版 ffmpeg 参数格式变了 | 改用 `duration=longest` |
| `-vf` 和 `-filter_complex` 同时用报错 | ffmpeg 不允许同时指定 | 把所有滤镜放进 `-filter_complex` |
| `conda run ffmpeg -filter_complex "..."` 引号混乱 | shell 多层转义问题 | 用 conda ffmpeg 的绝对路径直接调用 |
| conda ffmpeg 绝对路径获取 | 需要找到实际路径 | `conda run --name base which ffmpeg \| head -1` |
| 字幕在 720p 视频上太小 | 默认字幕字号适合 1080p | 42pt 普通 / 48pt 关键词 / 56pt 金句 |
| VP9 WebM overlay 叠加黑屏 | VP9 alpha 通道不被 ffmpeg 正确处理 | 用 ProRes 4444 MOV 容器代替 WebM |
| Whisper 中文识别英文术语出错 | 中英混合语音识别准确率有限 | AI 校对时重点检查英文术语 |
| 背景音乐被误删后又要用 | 临时文件自动清理 | 删前先问用户，说明哪些可重新生成哪些不能 |
| 背景音乐比视频短 | 免费音乐通常 2 分钟左右 | 用 `-stream_loop -1` 循环拼接，再用 `-t` 裁剪到视频时长 |
| Whisper 模型检查 glob 失败 | safetensors 文件路径格式可能变化 | 用 `ls -d` 检查模型目录是否存在即可，不要 glob 匹配内部文件 |
| ffmpeg grep libass 误判 | grep pattern `"^ ass"` 前导空格匹配不准 | 改用 `grep " ass"` 或 `grep -q " ass"` |
| Whisper 生成大量空段 | 识别末尾静音段产生空文本 | 识别后立即过滤：`segments = [s for s in segments if s['text'].strip()]` |
| 中文 MarginV=150 太靠上 | 双语字幕中文不需要移那么远 | Chinese MarginV=85，English MarginV=40，间距刚好 |
| PNG overlay 标题卡盖住视频 | stealth-browser 截图无透明背景 | 用 drawtext 滤镜直接渲染文字，不依赖 PNG |
| PingFang .ttc 路径找不到 | macOS 系统字体路径不固定 | 用 `/System/Library/Fonts/STHeiti Medium.ttc` |
| 标题居中挡脸 | 视频主体在画面中央 | 标题放在顶部 `y=50`，不挡内容 |

## 文件管理

### 输出文件命名规范

| 文件 | 命名 | 说明 |
|------|------|------|
| 原始识别 | `subs_raw.json` | whisper 输出，建议保留 |
| 校对后字幕 | `subs_final.ass` | AI 校对+标注后的 ASS 文件，建议保留 |
| 背景音乐 | `bg_music.mp3` | 可重新下载，删了没影响 |
| 循环后音乐 | `bg_music_looped.mp3` | 可重新生成，删了没影响 |
| 成品视频 | `{原标题}_炫酷字幕版.mp4` | 最终输出 |
| 封面图 | `{原标题}_封面.png` | 1280x720，与视频同目录 |
| 分享卡片 | `{原标题}_分享卡片.png` | 1080x1080，与视频同目录 |

### 工作目录

默认在 `/tmp` 下工作。如果用户指定了项目目录，则用该目录。

### 清理策略

任务完成后列出临时文件，询问用户是否删除：
- **删了没影响**：可重新生成的中间产物（提取的音频、下载的音乐、测试文件）
- **删了要重来**：耗时操作的产出（语音识别结果、AI 生成的字幕文件），建议保留到项目素材目录

## 使用方式

用户说"给这个视频加字幕"或"生成字幕版"时触发。需要用户提供：

1. **视频文件路径**（必须）
2. **背景音乐**（可选，不提供则不加）
3. **字幕风格偏好**（可选，默认三级样式）

收到请求后：
1. 运行 Step 0 环境检查
2. 运行 Step 1 语音识别
3. 运行 Step 2 AI 校对+标注+英文翻译，生成双语 ASS 文件
4. 询问是否需要背景音乐（Step 3）
5. 运行 Step 4 渲染输出（字幕+音乐）
6. 运行 Step 4.5 叠加标题卡 + 水印（询问水印文字）
7. 运行 Step 5 生成封面图、分享卡片、宣传文案
8. 列出临时文件，询问清理

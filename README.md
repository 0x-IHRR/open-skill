# Open Skill

开源的 AI Agent Skill 合集。每个 skill 都是一个独立的 Markdown 文件，可以被 Claude Code、Codex CLI 等 AI 代理框架直接加载使用。

## Skills

### [video-smart-subtitles](video-smart-subtitles/)

给中文视频一键生成带关键词高亮、双语字幕、背景音乐、标题卡、水印、封面图的成品视频。

**完整流程**：
```
原始视频 → 语音识别(mlx-whisper) → AI校对+标注+英文翻译 → 双语ASS字幕
  → ffmpeg烧录 → 标题卡+水印 → 封面图+分享卡片+宣传文案 → 成品视频
```

**核心特性**：
- 本地语音识别（Apple Silicon GPU 加速，不上传云端）
- 三级关键词标注（白色普通 / 青色关键词 / 橙色金句）
- 双语字幕（上中下英布局）
- 背景音乐自动循环混入
- 标题卡 + 水印（drawtext 滤镜）
- 封面图（1280x720）+ 分享卡片（1080x1080）
- 宣传文案（朋友圈、抖音标题、话题标签）

**环境要求**：macOS + Apple Silicon（M1/M2/M3/M4）

## 使用方法

### Claude Code

将 skill 目录复制到 `~/.claude/skills/`：

```bash
cp -r video-smart-subtitles ~/.claude/skills/
```

在对话中说"给这个视频加字幕"即可触发。

### Codex CLI

创建 symlink：

```bash
mkdir -p ~/.codex/skills
ln -s ~/.claude/skills/video-smart-subtitles ~/.codex/skills/video-smart-subtitles
```

## License

MIT

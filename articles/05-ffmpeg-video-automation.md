# 05 · 用 ffmpeg 代码合成视频：字幕、封面、批量出片

> Code-composed video with ffmpeg: karaoke captions, covers, and batch rendering — no editor GUI needed.

## 为什么用代码做视频

手动剪辑一条 40 秒视频要一小时；代码流水线搭好后，换脚本换配音就能批量出片，还能保证字幕位置、封面风格每条一致。做日更账号，这是必备技能。

## 基础命令

### 1. 图片序列合成视频（分镜图 + 配音）

```bash
ffmpeg -framerate 1/2.5 -i scene_%02d.png -i voice.mp3 \
  -c:v libx264 -pix_fmt yuv420p -r 30 -shortest out.mp4
```

### 2. 烧录字幕（ASS 逐词高亮）

先用脚本按词的时间戳生成 ASS 文件，再烧录：

```bash
ffmpeg -i in.mp4 -vf "ass=captions.ass" -c:a copy out.mp4
```

字幕样式要点（竖屏 1080×1920）：字号 64–80、粗体白字黑描边、位置放在画面高度 65%–72%（ASS 里用 `\pos(540,1300)` 一类坐标），每屏最多两行。

### 3. 平滑推镜（风景/播客背景）

```bash
ffmpeg -loop 1 -i bg.jpg -vf "zoompan=z='min(zoom+0.0008,1.15)':d=300:s=1920x1080" \
  -t 10 -c:v libx264 out.mp4
```

要点：运镜极克制，抖动和步行微晃最掉完播；开头第一帧就要是最好看的画面（首帧即封面）。

### 4. 截封面帧

```bash
ffmpeg -i out.mp4 -ss 00:00:01 -frames:v 1 cover.jpg
```

### 5. 压缩到方便手机上传（约 100MB 内）

```bash
ffmpeg -i in.mp4 -c:v libx264 -crf 20 -preset medium -c:a aac -b:a 160k out.mp4
```

## 批量化思路

- 脚本（选题→文案→分镜图→配音→合成）拆成独立步骤，每步产物落盘，失败只重跑一步。
- 每条视频一个目录：`script.txt / scenes/ / voice.mp3 / captions.ass / final.mp4 / cover.jpg`。
- 出片后自动抽帧检查：字幕有没有被遮挡、画面有没有静止段、音画是否同步。**交付前自查**比发布后改强一百倍。

## 常见坑

- 中文字体缺失导致字幕变方块：显式指定字体文件路径。
- 音频采样率不一致导致音画漂移：统一 `-ar 48000`。
- 平台限流与发布方式有关：有些平台云端直发会被限流，重要账号用手机 App 手动发布更稳，提前存稿 3 天。

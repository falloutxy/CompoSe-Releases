# CompoSe v0.11.0 Public Beta

在现有画布之外增加独立的「剪辑」工作区。入口在窗口左上方，项目名称旁的「画布｜剪辑」。

- 单轨时间线：修剪、分割、重排、左右方向键逐帧定位，以及缩放和适合窗口。
- 短片补到 3 秒或 4 秒：前补、后补或前后补，可用定格或黑场。单段建议名保留原名并加 `_3S` 或 `_4S`。
- 整条或逐段导出 MP4：默认源目录，也可以在开始导出前选择文件夹；摘要显示目标路径。
- 导出默认跟随源帧率，也可手动选 24、25 或 30 fps，保持补时后的时长。

适用于 Apple Silicon Mac，要求 macOS 14 或更新版本。DMG 内的应用使用临时签名，未经 Apple Developer ID 验证和公证。安装与首次启动说明见[下载页](https://github.com/falloutxy/CompoSe-Releases#下载与安装)。

```bash
shasum -a 256 -c CompoSe-0.11.0-Apple-Silicon.dmg.sha256
```

---

## English

v0.11.0 adds a separate editing workspace. Choose **Edit** next to **Canvas** at the top of the window.

- Trim, split, reorder, and step through clips on a zoomable single-track timeline.
- Pad short clips to 3 or 4 seconds using freeze frames or black at either end or both ends.
- Export the full timeline or individual clips as MP4. Use the source folder or choose a destination before exporting.
- Follow the source frame rate or select 24, 25, or 30 fps without changing the padded duration.

This Apple Silicon beta requires macOS 14 or later. The app is ad-hoc signed and is not notarized by Apple.

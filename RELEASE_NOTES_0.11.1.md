# CompoSe v0.11.1 Public Beta

**macOS 14 或更高版本 · Apple Silicon**

- 修复画布视频导出时的音轨插入失败。支持导出当前组，或按顺序合成全部非空组。
- ProRes 422 和 ProRes 4444 导出保留所选编码。有声或多组导出时也会检查成片的实际编码和音轨。
- 视频和图片检查器新增 22 项尺寸预设，包括 NTSC、PAL、DCI 和 8K UHD。锁定宽高比时等比例适配，保留所选预设并标出实际尺寸。
- 导出前检查目标文件，避免覆盖素材或未确认的文件。音频失败时可以仅对本次导出选择静音重试。

下载 `CompoSe-0.11.1-Apple-Silicon.dmg` 和对应的 `.sha256` 文件，校验后将应用拖入 Applications。此 Beta 为临时签名，未经 Apple 公证。安装方式见下载仓库的 README。

## English

**macOS 14 or later · Apple Silicon**

- Fixed failures while inserting audio tracks in canvas exports. Export the current group or join all non-empty groups in timeline order.
- ProRes 422 and ProRes 4444 exports preserve the selected codec. Audio and multi-group exports also validate the resulting codec and audio track.
- Added 22 media size presets for videos and images, including NTSC, PAL, DCI, and 8K UHD. With aspect ratio locked, the inspector keeps the selected preset and shows the fitted dimensions.
- Export checks protect source media and output files. If audio fails, you can retry that export with audio disabled.

Download `CompoSe-0.11.1-Apple-Silicon.dmg` and its `.sha256` sidecar. Verify the checksum before moving the app to Applications. This beta is ad-hoc signed and has not been notarized by Apple. See the download repository README for installation instructions.

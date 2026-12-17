# 2026，我是如何与 AI 一起写代码的 · 生成记录

百炼 CLI 2.24.0 `bl video ref --model happywan --resolution 480P --duration 45 --ratio 16:9 --watermark false --async --output json`，默认带声音，单候选。北京默认工作空间，配置 default。各任务的完整 `--prompt` 见对应同名文本文件，按下列顺序传入本地素材。无外部素材直剪。

## S01-v01

- 任务 `fb7f17df-b8b2-429d-a7e7-2ac376fec719`。回执 `takes/S01-v01-submit.json`，状态 `takes/S01-v01-status.json`。
- [完整提示词](takes/S01-v01.txt)。`--image` 顺序：`assets/R06-ikanban.png`、`assets/R10-days.png`、`assets/R21-avatar.jpg`。均为参考，未指定首帧。
- 输出 `takes/S01-v01.mp4`。本阶段仅生成和下载。

## S02-v01

[完整提示词](takes/S02-v01.txt)。`--image` 顺序：`assets/R18-bridge.png`（S01 末帧，提示词指定起幅）、`assets/R06-ikanban.png`、`assets/R10-days.png`、`assets/R21-avatar.jpg`、`assets/R22-character.jpg`（S01 第 22 秒定时抽帧）。`--ref-video` 顺序：`assets/R19-tail.mp4` [35,45)、`assets/R20-opening.mp4` [0,5)。状态 `takes/S02-v01-status.json`。

## 执行进度

- S01 已提交，按任务 ID 取回，无重复生成。
- S01 已下载：[S01-v01.mp4](takes/S01-v01.mp4)。
- S02 任务：`dceeb3ff-eaee-4780-9a6b-8f0b4c5006ee`，已提交。回执 `takes/S02-v01-submit.json`。
- S02 已下载：[S02-v01.mp4](takes/S02-v01.mp4)。两段生成完成，未审片、未选片。

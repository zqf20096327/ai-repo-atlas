# QuantiusBenignus/blurt

⭐ 112 · JavaScript · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/QuantiusBenignus/blurt) · [官网](https://extensions.gnome.org/extension/6742/blurt/) · 个人维护

**Linux GNOME 离线语音转文字输入扩展，基于 whisper.cpp**

GNOME Shell 扩展，通过快捷键或顶栏图标触发录音，用 whisper.cpp 将语音片段离线转录为文本并送入剪贴板/PRIMARY 选择，可在任意可编辑字段输入。支持三种推理路径：本地 whisper-cli、whisper.cpp 服务器、或 llamafile 项目的 whisperfile 单文件可执行。依赖 sox 录音、xsel/wl-copy 写剪贴板；提供 wsi 脚本内的配置块设定模型路径与服务器地址，支持多语言转录。适用于 GNOME 46–49 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线语音转文字，文本送入剪贴板，支持 X11 与 Wayland
- 三种推理方式：本地 whisper-cli、whisper.cpp 服务器、whisperfile
- 快捷键/鼠标触发录音与停止，图标颜色显示状态
- whisper 多语言转录，可经 -l 参数固定语言

## 适用场景

- 在 Linux 任意文本框中用语音输入文字
- 无网络环境下进行离线语音听写
- 通过 whisper.cpp 服务器加速转录

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5: **Blurt** is a simple Gnome shell extension based on the command line utility NoteWhispers, which itself, is built a
> L19: When Blurt is enabled (indicated with a̞ in the top bar), one can input text from speech into any editable field (s

## 星数曲线

```mermaid
xychart-beta
    title "QuantiusBenignus/blurt 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-26"]
    y-axis "stars" 109 --> 113
    line [111, 110, 111, 112, 112]
```

2026-11-27 111 → 2026-12-26 112（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9d4ecab14f6b` · [字段定义](../../DATASET.md)*

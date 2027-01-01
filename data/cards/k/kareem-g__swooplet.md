# kareem-g/swooplet

⭐ 82 · Rust · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/kareem-g/swooplet) · [官网](https://huggingface.co/kareemgameel/Swooplet-Omni-2B) · 个人维护

**本地运行的语音/文字控制电脑的 2.2B 参数小模型与桌面应用**

Swooplet 由一个本地多模态模型（Swooplet-Omni-2B，约 1.4 GB）和一个桌面弹窗应用组成：用户说出或输入指令，模型读取屏幕上的按钮、字段与菜单，生成点击、输入、滚动、拖窗等动作并逐步执行，全程可在无互联网的本机上运行。应用提供 dmg（Mac，M1 及以上）与 deb（Linux X11）安装包，首次启动时从 Hugging Face 下载模型；也可在设置中改用 OpenAI、Ollama 等外部 provider。删除、发送等风险动作执行前需人工确认；Linux Wayland 支持尚未提供，需使用 X11 会话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一本地模型 2.2B 参数/约 1.4 GB，离线完成看屏、听音、点击、输入等操作
- 命令级测试成绩公开：小型版打字命令 95%、语音命令 89%（各自测试集）
- 可在设置中切换任意 OpenAI 兼容 provider 或本地模型文件
- 后台模式使用独立鼠标指针与键盘（Linux X11）

## 适用场景

- 语音或文字一句话打开/切换应用并连续执行多步操作
- 让模型看屏幕回答问题、指认界面元素位置
- 无网络环境下在个人电脑上完成桌面自动化

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Tell your computer what to do. Type it or say it, and Swooplet does it.
> L81: For Macs with an Apple chip (M1 or newer). The app and the engine are in one file; Swooplet downloads the Swooplet-
> L166: Swooplet runs a local live-control runtime in the spirit of OpenSkydive: a streaming voice lane, an optional async

## 星数曲线

```mermaid
xychart-beta
    title "kareem-g/swooplet 星数(近 10 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2027-01-01"]
    y-axis "stars" 9 --> 89
    line [15, 68, 72, 76, 78, 79, 81, 83, 82, 82]
```

2026-12-18 15 → 2027-01-01 82（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `6947b59d8cdf` · [字段定义](../../DATASET.md)*

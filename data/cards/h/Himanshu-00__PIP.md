# Himanshu-00/PIP

⭐ 3 · Swift · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Himanshu-00/PIP) · 个人维护

**驻留 MacBook 刘海、本地理解你文件的 macOS AI 助手**

Pip 是一款运行在 MacBook 刘海（notch）位置的 macOS 应用，读取并索引用户文件后提供自然语言问答与文件管理：为每个文档生成一行描述、按语义搜索、回答文件内问题，并支持移动/重命名/去重等整理操作。大脑、语音、搜索与索引全部在设备上运行，仅用户主动发起的网络搜索联网。模型首次启动需下载约 7 GB。提供 Releases 的 DMG 安装包（未公证），也可用 Xcode 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地文件语义搜索：Spotlight + SQLite FTS5 + 句向量 + MobileCLIP 多源并行检索
- 为每个文档生成自有措辞的一行描述并按类型分组
- 本地语音（Kokoro-82M）与屏幕截图理解（Qwen3.5 视觉编码器）
- 文件整理操作先展示计划、需确认且可撤销

## 适用场景

- 用自己的话（含拼写错误、缩写、日期）查找 Mac 上的文件
- 从文档内容中直接回答问题（如上个月房租总额）
- 批量移动、重命名、整理文件夹或查找重复文件
- 在刘海处快速搜索、查看播放中的媒体和最近截图

## 场景标签

`AI 助手` `语义搜索` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L5: **An AI that lives in your MacBook notch and knows your files.**
> L84: |**Brain**|Qwen3.5-9B (4-bit) on MLX, with its own tool loop — Ollama as a fallback|

## 星数曲线

```mermaid
xychart-beta
    title "Himanshu-00/PIP 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3406001b9f99` · [字段定义](../../DATASET.md)*

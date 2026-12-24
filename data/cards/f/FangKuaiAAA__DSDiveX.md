# FangKuaiAAA/DSDiveX

⭐ 41 · JavaScript · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/FangKuaiAAA/DSDiveX) · 个人维护 · 中文 README

**macOS 电脑操作 Agent：截图轮次驱动 LLM 操控桌面**

面向 macOS（Apple Silicon）的 GUI 电脑操作 Agent，基于 Electron 38 + Swift 原生 helper + Python 语音 worker。以「持续快速无思考 LLM 轮次 + 截图」代替流式视频输入：每轮发送固定顺序的静态文本、最多 2 张截图与动态文本，模型输出 1-3 行工具 DSL 并行执行，支持点击、拖拽、窗口管理、聚焦搜索、AX 控件树直操等。语音链路全本地（Silero VAD + Qwen3-ASR-0.6B/MLX），带 180 条热词机制，双击 Esc 可随时停止。依赖 DeepSeek API Key（可换端点），需授予屏幕录制/辅助功能/输入监控/麦克风权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每轮 2 张截图 + 固定顺序提示词，静态前缀缓存命中约 41%
- 本地语音：Silero VAD + Qwen3-ASR-0.6B（MLX），热词上限 180 条，离线可用
- 工具 DSL 覆盖鼠标键盘、窗口排列、聚焦搜索、控制中心与 AX 控件操作
- 双击 Esc 暂停，运行日志落本地 runs/ 目录

## 适用场景

- 用语音或文字指令让 AI 代为操作 macOS 完成桌面任务
- 需要本地离线语音识别、不上传音频的桌面 Agent 场景
- 测试截图轮次路线与视频流路线的电脑操作 Agent 速度差异

## 场景标签

`GUI 自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L13: ## GUI 电脑操作Agent：用**持续的快速无思考 LLM 轮次 + 截图**代替流式视频输入，让模型像人一样看着屏幕操作 macOS。
> L32:  **利用 DeepSeek 的 LLM 调用关闭思考后响应极快的优势构建。**
> L35: - 平台：macOS（Apple Silicon / arm64），Electron 38 + Swift 原生 helper + Python 语音 worker

## 星数曲线

```mermaid
xychart-beta
    title "FangKuaiAAA/DSDiveX 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 24 --> 42
    line [25, 39, 41]
```

2026-12-21 25 → 2026-12-24 41（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f83297619b3b` · [字段定义](../../DATASET.md)*

# FangKuaiAAA/DSDiveX

⭐ 46 · JavaScript · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/FangKuaiAAA/DSDiveX) · 个人维护 · 中文 README

**语音驱动的 macOS GUI 电脑操作 Agent，关思考 LLM 快速执行**

面向 macOS（Apple Silicon）的桌面 AI 操作 Agent：用户以语音或文字下达指令，系统经 Silero VAD 切句、本地 Qwen3-ASR-0.6B（MLX）离线识别后驱动 Agent 循环——每轮发送 2 张截图与文本上下文给 DeepSeek（关闭思考模式），模型输出 1-3 行工具 DSL，经 Swift 原生 helper 以 CGEvent/AX 控件树执行点击、输入、窗口管理。通过静态前缀缓存、192 token 输出上限、最多 3 个工具并行等手段压低往返延迟。限制：暂不支持 Windows，模型默认绑定 DeepSeek，需要屏幕录制/辅助功能等多项系统权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 无思考 LLM 轮次 + 截图对比驱动，实测动作间隔最快 0.889s
- 本地 Silero VAD + Qwen3-ASR-0.6B（MLX）离线语音识别，含 180 条热词机制
- Swift 原生 helper 支持 AX 控件树直操、窗口管理、聚焦搜索
- 静态文本前置实现约 41% 前缀缓存命中

## 适用场景

- 用语音指挥电脑打开应用、搜索文件、整理窗口
- 让 Agent 自动完成浏览器里的查找和表单操作
- 在 Apple Silicon Mac 上体验低延迟的桌面自动化

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: 这是一个GUI电脑操作AIAgent：用持续的快速无思考 LLM 轮次，对比截图代替流式视频输入，操作间隔短达0.889s。
> L90: - **全本地**：Silero VAD 切句 + **Qwen3-ASR-0.6B（MLX）** 识别，不上传音频、离线可用。
> L105: |模型|DeepSeek（自带 API Key，端点可换）|GPT‑6.1 Terra（闭源，仅 ChatGPT 桌面端）|

## 星数曲线

```mermaid
xychart-beta
    title "FangKuaiAAA/DSDiveX 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 23 --> 48
    line [25, 39, 41, 46]
```

2026-12-21 25 → 2026-12-25 46（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `077afddc0a4f` · [字段定义](../../DATASET.md)*

# FangKuaiAAA/DSDiveX

⭐ 50 · JavaScript · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/FangKuaiAAA/DSDiveX) · 个人维护 · 中文 README

**语音驱动的 macOS GUI 电脑操作 Agent，用截图+关闭思考的快速 LLM 轮次操作桌面**

面向 macOS（Apple Silicon）终端用户的语音驱动电脑操作工具：本地 Silero VAD + Qwen3-ASR-0.6B（MLX）离线识别语音并经热词校正后注入 Agent，主循环每轮发送当前截图、上一次操作前截图与文本上下文，调用 DeepSeek（关闭思考、max_tokens=192、静态前缀缓存命中约41%）输出最多 3 个并行工具 DSL，经 Swift helper（ScreenCaptureKit 抓屏、CGEvent 注入、AX 控件树）执行真实桌面操作，实测相邻操作间隔最快 0.889s。基于 Electron 38 + Swift helper + Python 语音 worker，平台暂仅支持 macOS。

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

- 语音链路全本地：Silero VAD 切句 + Qwen3-ASR-0.6B（MLX）识别，不上传音频
- 围绕 DeepSeek 关闭思考后的低首字延迟构建，动作→动作最快 0.889s
- Swift 原生 helper 支持 AX 控件树直操、窗口管理、聚焦搜索与 0–1000 归一化坐标
- 静态文本前置的前缀缓存设计（命中约 41%），每轮最多 3 个工具并行执行

## 适用场景

- 说一句话让 AI 替我打开浏览器、填网址、点击按钮完成操作
- 语音口述指令并随时插话修正，让 Agent 边听边做
- 在 macOS 上用截图对比替代视频流的轻量电脑操作 Agent

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L21: 这是一个GUI电脑操作AIAgent：用持续的快速无思考 LLM 轮次，对比截图代替流式视频输入，默认的窗口控件树，默认app列表，3工具并行调用打造极快的速度。
> L95: - **全本地**：Silero VAD 切句 + **Qwen3-ASR-0.6B（MLX）** 识别，不上传音频、离线可用。
> L130:  Swift helper（抓屏 / CGEvent 鼠标键盘 / AX 控件 / 窗口 / 聚焦） ──> 真实桌面

## 星数曲线

```mermaid
xychart-beta
    title "FangKuaiAAA/DSDiveX 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 23 --> 52
    line [25, 39, 41, 46, 50]
```

2026-12-21 25 → 2026-12-26 50（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6827c65d5962` · [字段定义](../../DATASET.md)*

# FangKuaiAAA/DSDiveX

⭐ 55 · JavaScript · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/FangKuaiAAA/DSDiveX) · 个人维护 · 中文 README

**语音驱动的 macOS GUI 电脑操作 AI Agent**

运行在 macOS（Apple Silicon）上的桌面操作 Agent：用户语音经本地 Silero VAD 切句与 Qwen3-ASR-0.6B（MLX）识别后转为指令，Agent 每轮发送固定顺序的 [静态文本, 截图×2, 动态文本] 请求给 DeepSeek（关闭思考模式），解析输出 1–5 行工具 DSL，经 Swift helper 以 CGEvent/AX 控件树操作真实桌面。README 实测相邻操作间隔最快 0.889s，前缀缓存命中约 41%。仅支持 macOS arm64，需自带 DeepSeek API Key 与本地模型包，需屏幕录制/辅助功能/输入监控/麦克风权限。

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

- 关闭 LLM 思考模式 + 截图对比替代视频流，实测操作间隔最快 0.889s
- 静态前缀置于请求头部，前缀缓存命中约 41%
- 全本地语音链路：Silero VAD + Qwen3-ASR（MLX），180 条热词，离线可用
- 通过原生系统 API 操作，支持 AX 控件树直操（press/set/focus）

## 适用场景

- 说一句话让 AI 替我打开浏览器、找仓库、点按钮
- 语音控制 macOS 上的窗口排列与 App 切换
- 无网络时本地识别语音并操作电脑

## 场景标签

`GUI 自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L21: 这是一个GUI电脑操作AIAgent：用持续的快速无思考 LLM 轮次，对比截图代替流式视频输入，默认的窗口控件树，默认app列表，单轮最多 5 个工具按顺序执行（间隔 30ms、同一工具可重复）打造极快的速度。
> L95: - **全本地**：Silero VAD 切句 + **Qwen3-ASR-0.6B（MLX）** 识别，不上传音频、离线可用。
> L125: 麦克风 ──VAD切句──> 本地 Qwen3-ASR(MLX) ──文本──> Agent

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `bbda9c045203` · [字段定义](../../DATASET.md)*

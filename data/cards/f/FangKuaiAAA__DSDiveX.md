# FangKuaiAAA/DSDiveX

⭐ 61 · JavaScript · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/FangKuaiAAA/DSDiveX) · 个人维护 · 中文 README

**语音驱动的 macOS GUI 电脑操作 Agent，专为 DeepSeek 优化**

基于 Electron + Swift 原生 helper + Python 语音 worker 的桌面操作 Agent：用户语音下指令，本地 Silero VAD 切句、Qwen3-ASR-0.6B（MLX）离线识别后交给 Agent 循环执行。每轮发送 2 张截图与固定结构的文本上下文（静态前缀命中 DeepSeek 缓存约 41%），模型以关思考模式输出 1-5 行工具 DSL，流式逐行立即执行，通过 CGEvent/AX 控件操作真实桌面。仅支持 macOS（Apple Silicon/arm64），模型与安装包分开打包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地语音链路：Silero VAD + Qwen3-ASR（MLX）离线识别，热词上下文提升 App 名与专有名词识别
- 截图前后对比代替视频流，静态文本前置命中 DeepSeek 前缀缓存约 41%
- 流式逐行执行工具 DSL（点击/拖拽/AX 控件/窗口管理/聚焦搜索等约 20 个工具）
- 事件驱动等待与单次执行铁律，输出 done/fail 自行判定任务结束

## 适用场景

- 对着麦克风说一句指令让 AI 代为操作电脑完成浏览器、访达等任务
- 需要离线语音输入与本地识别的桌面自动化
- 用自带 API Key 的 DeepSeek 端点驱动 GUI Agent 实验

## 场景标签

`GUI 自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L16: 这是一个GUI电脑操作AIAgent：用持续的快速无思考 LLM 轮次，前后对比式截图代替视频输入，默认的窗口控件树，默认app列表，单轮最多 5 个工具、流式输出一行立刻执行一行（同一工具可重复，不等整段输出）打造极快的速度。
> L98: - **全本地**：Silero VAD 切句 + **Qwen3-ASR-0.6B（MLX）** 识别，不上传音频、离线可用。
> L131:       │  规划(可选,默认跳过) → 循环 { 截图+环境 → LLM 1~5 行工具 → 流式逐行立即执行 → 统一事件驱动等待 }

## 星数曲线

```mermaid
xychart-beta
    title "FangKuaiAAA/DSDiveX 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 22 --> 64
    line [25, 39, 41, 46, 50, 55, 61]
```

2026-12-21 25 → 2026-12-28 61（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `022a2f6bb35d` · [字段定义](../../DATASET.md)*

# FangKuaiAAA/DSDiveX

⭐ 95 · JavaScript · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/FangKuaiAAA/DSDiveX) · 个人维护 · 中文 README

**语音驱动的桌面 GUI 电脑操作 Agent，基于 DeepSeek**

基于 Electron 构建的 GUI 语音电脑操作 Agent：用户语音下达指令，本地 Qwen3-ASR（macOS 用 MLX、Windows 用 llama.cpp Vulkan）识别后注入 Agent，模型通过前后对比截图与状态信息每轮输出工具 DSL，经原生 helper（macOS Swift AX / Windows UIAutomation）操作电脑。通过关闭思考的 DeepSeek 调用、固定前缀缓存、流式逐行执行将动作间隔压至 0.889s；提供 maybe_done/may_wait 标记机制提示模型确认完成或等待。目前版本 0.5.0，支持 macOS（Apple Silicon）与 Windows（x64），部分功能仍在完善。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每轮 2 张截图 + 固定说明书前缀缓存（命中约 41%）的轻量操作路线
- maybe_done/may_wait 标记机制，处理任务完成误判与加载等待场景
- 全本地语音链路：Silero VAD + Qwen3-ASR-0.6B，180 条热词，离线可用
- 通过 macOS AX / Windows UIAutomation 控件树直接操作

## 适用场景

- 语音口述让 Agent 自动完成打开网页、找文件、加日程等桌面操作
- 无语音模式下键入指令让 Agent 操控 GUI
- 在 Apple Silicon Mac 或 Windows x64 上本地离线识别语音指令

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18:  *这是一个GUI语音电脑操作AIAgent：\
> L54:  - **macOS**：Apple Silicon（arm64），Electron 45 + Swift 原生 helper + Python 语音 worker（MLX）
> L135: - **全本地**：Silero VAD 切句 + **Qwen3-ASR-0.6B** 识别，不上传音频、离线可用。识别后端按平台：macOS 用 **MLX**（`qwen3mlx`），Windows 用 **llama.c

## 星数曲线

```mermaid
xychart-beta
    title "FangKuaiAAA/DSDiveX 星数(近 11 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 19 --> 100
    line [25, 39, 41, 46, 50, 55, 61, 80, 86, 94, 94]
```

2026-12-21 25 → 2027-01-02 94（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `ce9ad3133dae` · [字段定义](../../DATASET.md)*

# FangKuaiAAA/DSDiveX

⭐ 86 · JavaScript · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/FangKuaiAAA/DSDiveX) · 个人维护 · 中文 README

**语音驱动的 GUI 电脑操作 Agent，说话即操作桌面**

基于 Electron 的语音驱动 GUI 电脑操作 Agent，支持 macOS（Apple Silicon）与 Windows（预览）。用户口述指令后，本地语音识别（Silero VAD + Qwen3-ASR-0.6B，热词机制）转为指令，Agent 以关闭思考的 DeepSeek LLM 进行快速轮次，每轮发送固定说明书 + 最多 2 张截图 + 动态上下文，输出极简工具 DSL 并流式逐行执行，通过原生 helper（macOS Swift / Windows Python）操作系统 API。实测操作间隔最快 0.889s。限制：版本 0.4.1，作者声明部分功能未完善。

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

- 语音全本地识别：Silero VAD + Qwen3-ASR-0.6B，180 条热词，离线可用
- 无思考快速 LLM 轮次 + 截图前后对比，实测操作间隔最快 0.889s，前缀缓存命中约 41%
- maybe_done / may_wait 提醒机制减少重复操作与过度操作
- 通过原生系统 API 执行（macOS AX / Windows UIAutomation 控件树直操）

## 适用场景

- 用一句话让 AI 帮我打开浏览器、找 GitHub 仓库、填网址
- 添加日程、找文件等日常桌面操作交给语音指令
- 在 macOS 或 Windows 上以语音方式免手操作电脑

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L18:  *这是一个GUI语音电脑操作AIAgent：\
> L49:  **利用 DeepSeek 的 LLM 调用关闭思考后响应极快的优势构建。**
> L54:  - **macOS**：Apple Silicon（arm64），Electron 38 + Swift 原生 helper + Python 语音 worker（MLX）

## 星数曲线

```mermaid
xychart-beta
    title "FangKuaiAAA/DSDiveX 星数(近 9 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 19 --> 92
    line [25, 39, 41, 46, 50, 55, 61, 80, 86]
```

2026-12-21 25 → 2026-12-31 86（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `cdaddaa83885` · [字段定义](../../DATASET.md)*

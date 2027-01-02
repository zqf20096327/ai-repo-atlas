# FangKuaiAAA/DSDiveX

⭐ 94 · JavaScript · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/FangKuaiAAA/DSDiveX) · 个人维护 · 中文 README

**语音驱动的 GUI 电脑操作 Agent，说话即操作桌面**

基于 Electron 的语音电脑操作 Agent：用户语音下指令，本地 Silero VAD + Qwen3-ASR-0.6B 转写后注入 Agent，每轮发送固定说明书前缀 + 最多 2 张截图 + 动态文本给 DeepSeek（关闭思考、流式输出），模型输出极简工具 DSL 逐行立即执行，通过原生系统 API 操作电脑，可选 AX/UIA 控件树直操。支持 maybe_done/may_wait 提醒机制、双击 Esc 急停。仅支持 macOS（Apple Silicon）与 Windows（x64）。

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

- 关闭思考的 DeepSeek 快速轮次，实测动作间隔最快 0.889s，前缀缓存命中约 41%
- 全本地语音识别（Silero VAD + Qwen3-ASR，MLX/llama.cpp Vulkan）+ 180 条热词
- maybe_done/may_wait 主动状态提醒机制减少重复点击与多余操作
- 通过原生 helper（macOS Swift / Windows Python）执行，可选 AX/UIA 控件树直操

## 适用场景

- 用语音让 AI 帮我打开浏览器、找仓库、加日程、找文件
- 不想手动点击，动嘴完成 GUI 软件操作流程
- 离线语音输入指令，本地转写不依赖云端 ASR

## 场景标签

`GUI 自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L18:  *这是一个GUI语音电脑操作AIAgent：\
> L15: ## 无需语音按钮，无需发送键，你只需要说话，你说话，它立刻帮你操作电脑。
> L53: ## 现支持macOS与Windows（预览）！！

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `b1ab15494b08` · [字段定义](../../DATASET.md)*

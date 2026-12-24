# isdou/colab-studio

⭐ 3 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/isdou/colab-studio) · [官网](https://colab.isdou.dev/) · 个人维护 · 中文 README

**macOS 桌面端 Google Colab 图形化工作台：零代码运行 18 个 AI 任务**

基于 Antigravity MCP App 与官方 google-colab-cli 构建的 macOS 应用，把 Google Colab 云端 GPU 包装成图形工作台：用户选显卡档位（T4/L4/A100/G4）、填表单即可运行 18 个内置 AI 工作流，覆盖文生视频、SDXL-Turbo 生图、faster-whisper 字幕、F5-TTS 配音、Demucs 分离、Qwen2.5 微调与临时 API 等，产物自动回传本地。支持多 Google 账号 CU 聚合、任务排队复用实例、本机后台看门狗防忘关机；任务经本地 MCP Server 直连 Colab 运行时，不消耗对话 Token。仅支持 macOS，需 Node.js 20+，算法消耗用户自有的 Colab Compute Units。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 18 个内置 AI 工作流：视频生成、SDXL 生图、字幕、TTS、人声分离、LoRA 微调、临时 LLM API 等
- 多 Google 账号算力点（CU）聚合与同屏切换
- 四档云端显卡点选 + 30/60 分钟本机看门狗自动关机
- 任务经本地 MCP Server 直连，0 对话 Token 消耗

## 适用场景

- 用 Colab 订阅算力零代码跑文生视频、生图、字幕等任务
- 聚合多个 Google 账号的闲置 CU 提高可用时长
- 防止忘记关机烧光 Colab 算力点
- 把本机视频/音频文件上传云端批量处理并自动回传

## 场景标签

`图像生成` `视频生成` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L43: **Colab Studio** 是由独立开发者工作室 isdou 打造的 **macOS 原生风格 Google Colab 图形化创作工作台**，基于 **Antigravity MCP App** 与官方 `google-c
> L89: |**工具（5）**|搭建临时大模型接口|**llama.cpp Server + Qwen2.5**（7B / Coder-14B / 32B GGUF，OpenAI 兼容）|L4|本地兼容 API|

## 星数曲线

```mermaid
xychart-beta
    title "isdou/colab-studio 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `34763c1ff61a` · [字段定义](../../DATASET.md)*

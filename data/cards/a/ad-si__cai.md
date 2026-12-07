# ad-si/cai

⭐ 207 · Rust · ISC · 推送 2026-12-01 · [GitHub](https://github.com/ad-si/cai) · [官网](https://crates.io/crates/cai) · 个人维护

**命令行 AI 工具：终端直接调用多家模型获取结果**

用 Rust 编写的 CLI 工具，将文本问答、图像/视频/音乐生成、OCR、文本改写等 AI 任务封装为高级子命令（如 cai value、cai image、cai ocr），用户无需自行处理提示词。支持 Anthropic、OpenAI、Google、Groq、DeepSeek、xAI 等云服务商，以及本地 Ollama/Llamafile 与 Apple 端侧模型；可并发询问多个模型，输出带语法高亮。使用前需配置 API key；也可通过 Codex/Claude Code CLI 将调用计入订阅额度。通过 cargo 或 Homebrew 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | ISC |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文本、图像、视频、音乐生成、OCR 等高级子命令
- 支持十余家云服务商及本地 Ollama/Llamafile/Apple 端侧模型
- 可同时向多个模型发送 prompt 并对比结果
- 可经 Codex/Claude Code CLI 复用 ChatGPT/Claude 订阅额度

## 适用场景

- 在终端直接向 LLM 提问获取答案
- 从命令行生成图像、视频或音乐
- 对图片/PDF 执行 OCR 识别
- 对剪贴板文本进行改写或判断

## 场景标签

`OCR` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L1: # `cai` - User friendly CLI tool for AI tasks
> L23: - Support for models by
> L33:  - Local LLMs via [Ollama] and [Llamafile]

## 星数曲线

```mermaid
xychart-beta
    title "ad-si/cai 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-21", "2026-11-27", "2026-12-06", "2026-12-07"]
    y-axis "stars" 202 --> 208
    line [203, 204, 205, 206, 207, 207]
```

2026-11-07 203 → 2026-12-07 207（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ee15a53edcae` · [字段定义](../../DATASET.md)*

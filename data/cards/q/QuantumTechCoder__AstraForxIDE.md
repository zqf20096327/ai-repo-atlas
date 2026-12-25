# QuantumTechCoder/AstraForxIDE

⭐ 3 · MIT · 推送 2026-12-04 · [GitHub](https://github.com/QuantumTechCoder/AstraForxIDE) · 个人维护

**Rust/Tauri 构建的原生轻量代码编辑器，AI 为可选功能**

用 Rust、Tauri v2、SolidJS 与 CodeMirror 6 构建的原生桌面 IDE，主打轻量与可定制：目标安装包约 10–15 MB、空闲内存低于 80 MB、冷启动低于 200 ms，支持主题、键位、布局与面板预设定制。核心组件包括文件监视与搜索、原生 PTY 终端、按需 LSP 多路复用。AI 作为可选侧功能：BYOK 接入多家模型服务商或自定义 OpenAI 兼容端点（密钥存 OS 钥匙串），或一键本地 Ollama，探测 CPU/GPU/RAM 后按显存自动拉取匹配的量化模型。README 未给出安装步骤，项目处于架构规划阶段（PLAN1.md 路线图）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ~10–15 MB 安装包、<80 MB 空闲内存、<200 ms 冷启动的资源目标
- 硬件探测（CPU SIMD/GPU/内存）后一键拉取匹配 VRAM 的本地 Ollama 量化模型
- Universal BYOK：OpenAI/Anthropic/Gemini/DeepSeek/Groq/OpenRouter 及自定义 OpenAI 兼容端点
- 内联 AI diff（Ctrl+K）与 ghost-text 补全，AI 不用时不占资源

## 适用场景

- 在低配机器上获得轻量代码编辑体验
- 用本地 Ollama 模型做代码补全与内联修改
- 用自有 API key 接入多家模型辅助编码

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L13: Modern IDEs ship an entire Chromium + Node runtime, routinely consuming **500 MB–1.5 GB of RAM** at idle. **AstraFo
> L17: 3. **Optional AI Side Feature**: Universal BYOK + 1-click hardware-aware local Ollama, with zero overhead when not 
> L36: - **Hardware-Aware AI (`astra-specs` + `astra-ai`)**:

## 星数曲线

```mermaid
xychart-beta
    title "QuantumTechCoder/AstraForxIDE 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `a07729630ed2` · [字段定义](../../DATASET.md)*

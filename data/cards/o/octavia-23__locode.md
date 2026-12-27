# octavia-23/locode

⭐ 20 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/octavia-23/locode) · 个人维护

**面向 <16GB 显存的本地 AI 编码代理，Windows 桌面与 CLI**

本地优先的 AI 编码代理：通过 GPU/RAM 分载、KV cache 精度选择、上下文预算和优化预设（performance/balanced/low-memory/battery-saver）在低显存硬件上运行开源权重模型。提供 Windows x64 桌面应用（Tauri，内置 Vulkan llama.cpp 运行时）与 Node.js CLI 两种形态，带文件树、代码编辑、Git 面板、多标签终端的工作区；代理具备多策略文件编辑、编辑前审批门与回滚快照、tsc/pytest/cargo 等自动验证。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Vulkan llama.cpp 运行时，零配置桌面安装包（含 8 模型 GGUF 目录与 SHA-256 校验下载）
- 多策略编辑 + 审批门 + /undo 回滚快照 + 自动验证（tsc/pytest/cargo check）
- 上下文窗口 4K–256K 可切换，KV cache q8_0/q4_0/f16 可选，逐轮 tok/s 遥测
- 自定义推理引擎：可换 CUDA 构建或任意 OpenAI 兼容服务器 URL

## 适用场景

- 在低显存笔记本 GPU 上本地运行小模型做代码检查与修复
- 本地推理保证代码隐私不外传
- 通过 CLI 在终端以交互/单次提示模式驱动代理改代码
- 接入 Groq/Gemini/OpenAI 等云 API 作为本地模型的替代后端

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Locode is a local-first AI coding agent built to get the **best possible performance and reliability out of any open
> L70: |**llama.cpp**|Local|Managed `.gguf` (`Spark X2.6 4B`, `LFM3 1.7B`, or any GGUF)|Up to 262k tokens|Bundled Vulkan s

## 星数曲线

```mermaid
xychart-beta
    title "octavia-23/locode 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 14 --> 21
    line [15, 17, 19, 20]
```

2026-12-24 15 → 2026-12-27 20（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `cf31aa6b8ae7` · [字段定义](../../DATASET.md)*

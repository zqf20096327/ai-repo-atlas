# siriwiz/wizza-engine

⭐ 203 · C++ · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/siriwiz/wizza-engine) · [官网](https://wizzaengine.netlify.app/) · 个人维护

**本地 LLM 推理引擎：Windows/Linux 桌面与服务器运行 GGUF 模型**

面向本地运行大模型的推理引擎，提供 Windows 桌面端（Wizza Desktop）与 Linux 服务端两种形态，读取 GGUF 格式模型（支持多种量化等级），内置 AutoTune 按 GPU、CPU 与内存检查配置，并自动打包模型分片。通过 OpenAI 兼容与 Anthropic 兼容 API 在本地端口暴露推理服务，可被 OpenAI 兼容客户端直接调用。模型需单独下载 GGUF 并保持分片命名完整；MIT 许可，捆绑软件与模型权重保留各自许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 AutoTune：检测 GPU、CPU 与可用内存自动调参
- 提供 OpenAI 兼容与 Anthropic 兼容 API（127.0.0.1:8090/v1）
- 支持 4 个模型的多种 GGUF 量化，按显存与内存选择
- Windows 桌面端带 GPU 遥测与图形界面

## 适用场景

- 在本地 Windows 机器上运行 GGUF 量化模型进行聊天推理
- 在 Linux 服务器上启动推理服务供局域网客户端调用
- 用已有 OpenAI 兼容客户端接入本地模型端点

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10:  API OpenAI + Anthropic
> L40: Open Studio or point an OpenAI-compatible client at `http://127.0.0.1:8090/v1`.
> L44: **All four models support multiple GGUF quantizations.** The table shows one example per model. Choose a quant that

## 星数曲线

```mermaid
xychart-beta
    title "siriwiz/wizza-engine 星数(近 7 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 210
    line [22, 86, 104, 146, 166, 193, 193]
```

2026-12-26 22 → 2027-01-02 193（+171）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e5952421558a` · [字段定义](../../DATASET.md)*

# gpustack/genie

⭐ 21 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/gpustack/genie) · 组织维护

**面向 Apple Silicon 编程 Agent 的本地 LLM 推理引擎**

为 Apple Silicon 构建的本地 LLM 推理引擎，以单个自包含二进制发布，内嵌 Metal kernel 库，无需外部运行时依赖与本地配置。通过 OpenAI Chat/Responses 与 Anthropic Messages API 提供服务，支持按需多模型挂载/唤醒、连续批处理、推测解码与 NVMe MoE 流式加载；直接读取 MLX 兼容量化权重。要求 arm64 与 macOS 14.0+，通过 npm 全局安装，运行需 Node.js 18+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制分发，内嵌 Metal kernel，零配置启动本地模型服务
- 按需多模型唤醒（attach/detach），空闲模型自动休眠
- genie plan 在下载权重前预演推荐配置与最大上下文矩阵
- 提供 OpenAI 与 Anthropic Messages 兼容 API 接入编程 Agent

## 适用场景

- 在 Mac 上为 Claude Code/Codex/Pi 等编程 Agent 提供本地模型后端
- 按统一内存容量选择并运行量化开源模型
- 多个模型按请求名称按需加载与切换

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: Genie is a local LLM inference engine built for Apple Silicon. It ships as a single self-contained binary with embed
> L17: - **Clients & Agents**: OpenAI Chat/Responses, Anthropic Messages (Claude Code / Codex / Pi), SystemOne / Jev / Cle
> L60: npm install -g @gpustack/genie

## 星数曲线

```mermaid
xychart-beta
    title "gpustack/genie 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 22
    line [10, 12, 14, 16, 21, 21]
```

2026-12-18 10 → 2027-01-02 21（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5f5907420e95` · [字段定义](../../DATASET.md)*

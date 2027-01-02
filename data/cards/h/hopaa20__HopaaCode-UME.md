# hopaa20/HopaaCode-UME

⭐ 3 · HTML · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/hopaa20/HopaaCode-UME) · [官网](https://hopaa20.github.io/HopaaCode-UME/) · 个人维护

**本地运行 GGUF 模型的 Windows 桌面应用，含 Agent 与 API**

面向 Windows 桌面的本地 LLM 运行应用：通过 llama.cpp 在自有硬件上推理 GGUF 模型，提供模型库与 GGUF 检视、运行时管理、基准测试、OpenAI/Anthropic 适配器、带认证的本地 OpenAI 兼容 API、Agent 工作区与多模型流水线（planner/worker/critic）、GodMode 多模型竞速过滤，并可检测启动 Ghidra/APK/ILSpy 逆向工程工具链。All-in-One 安装包含 CPU、CUDA 12.4 与 Vulkan 后端；安装包未签名，源码仓库私有，按专有许可提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 llama.cpp 本地推理 GGUF 模型，支持流式输出与吞吐量测量
- OpenAI 兼容与 Anthropic 适配器及经认证的本地回环 API
- Agent 工作区、planner/worker/critic 流水线与 GodMode 多模型竞速
- 检测并启动 Ghidra / APK / ILSpy 逆向工程工具链

## 适用场景

- 在自己的 Windows 硬件上运行 GGUF 模型并对比吞吐
- 通过本地 OpenAI 兼容 API 接入自有工具
- 在 Agent 工作区运行多模型流水线任务
- 配合 Ghidra/APK/ILSpy 做逆向工程辅助

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: HopaaCode UME is a native Windows desktop application for running GGUF language models on
> L6: your own hardware, with optional cloud providers, agents, multi-model pipelines, plugins and
> L7: an authenticated local OpenAI-compatible API. It opens a real Win32 + WebView2 window â€” not a

## 星数曲线

```mermaid
xychart-beta
    title "hopaa20/HopaaCode-UME 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `bfc4fc006a56` · [字段定义](../../DATASET.md)*

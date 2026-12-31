# guelfoweb/orbit

⭐ 19 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/guelfoweb/orbit) · 个人维护

**CPU 本地 agentic AI 运行时：本地推理+工具调用**

Python 编写的本地 AI 运行时，默认 CPU 执行，终端客户端与本地 Web GUI 共享同一服务端。内置自行构建的 llama.cpp 后端处理分词、推理、流式与模型状态，无需单独安装推理服务器。功能覆盖本地聊天、模型选择的工具调用（可运行本地 shell 命令）、文档读取（Word/PDF）与静态制品分析（ANALYSIS），后者在 bubblewrap 沙箱中运行生成的 Python 代码。维护模型注册表，标注已验证的量化版本及其资格范围；仅 x86_64 Linux 为合格平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 vendored llama.cpp 后端，CPU 执行默认，无需外部推理服务器
- 终端与本地 Web GUI 共享同一运行时，服务端-客户端分离架构
- 工具调用带参数校验、权限与执行检查，ANALYSIS 在 bubblewrap 沙箱运行
- 模型注册表标注验证过的量化版本与资格范围，含 Inkling 方向转向功能

## 适用场景

- 在无 GPU 的普通硬件上运行本地 LLM 聊天与工具调用
- 对本地 PDF/DOCX/静态制品做模型辅助的沙箱化分析
- 需要本地服务端与多客户端（终端/GUI）连接的部署方式

## 场景标签

`推理引擎` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Orbit is a Python local-AI runtime with CPU execution by default. It combines local
> L7: The runtime manages tools, sessions, evidence, verification and bounded repair.
> L8: The integrated llama.cpp backend handles tokenization, inference, streaming and

## 星数曲线

```mermaid
xychart-beta
    title "guelfoweb/orbit 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-27", "2026-12-31"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-12-02 18 → 2026-12-31 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d53c54876c1a` · [字段定义](../../DATASET.md)*

# buckster123/CerebroCortex-RS

⭐ 20 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/buckster123/CerebroCortex-RS) · 个人维护

**给自主 AI agent 提供认知记忆基底的纯 Rust 存储系统**

面向自主 AI agent 的记忆基底层：将记忆建模为随时间演化的认知/几何结构，实现 ACT-R+FSRS 遗忘曲线、六种记忆类型与四层固化、扩散激活检索、拓扑（flag-complex 同调）加权，以及视觉/音频/体测数据的全模态编码接入。通过 67 工具 MCP stdio 服务器接入 MCP 宿主（Gemini CLI 等），另提供 REST+Web 观测台、CLI 与 Slint 桌面界面，数据存于单个 SQLite 文件。安装方式为 git clone 后以 Cargo 构建发布二进制；首次写入时下载 BAAI/bge-small-en-v1.5 等模型权重。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 67 工具 MCP stdio 服务器，可接入 MCP 宿主
- ACT-R+FSRS 遗忘计算与 Collins & Loftus 扩散激活检索
- 9 格式摄取（Markdown/PDF/图像/.wav/体测遥测等）与 1536d 视觉搜索
- 内置纯 Rust 推理运行时，支持 AVX512/AVX2/NEON，可选 Vulkan/CUDA

## 适用场景

- 为多 agent 系统提供带共享/私有作用域的持久记忆
- 通过 MCP 把记忆读写接入现有 agent 工作流
- 用 Web 观测台查看记忆图谱、遗忘曲线与固化报告

## 场景标签

`Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Pure-Rust cognitive, topological, omni-modal &amp; onboard-SLM memory substrate for autonomous AI agents.
> L67: ### Wire into Google Antigravity (`agy`), Gemini CLI, or any MCP host
> L98: |**MCP Server**|`cerebro-mcp` (`crates/cerebro-mcp`)|67-tool newline-delimited JSON-RPC 2.0 (`"2024-11-05"`) stdio 

## 星数曲线

```mermaid
xychart-beta
    title "buckster123/CerebroCortex-RS 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-22", "2026-12-26", "2027-01-02"]
    y-axis "stars" 15 --> 21
    line [16, 17, 18, 20, 20]
```

2026-12-04 16 → 2027-01-02 20（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `960acad54e42` · [字段定义](../../DATASET.md)*

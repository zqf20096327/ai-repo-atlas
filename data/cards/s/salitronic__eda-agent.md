# salitronic/eda-agent

⭐ 487 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/salitronic/eda-agent) · [官网](https://salitronic.com/eda-agent) · 个人维护

**MCP 服务器：让 AI 驱动 Altium/KiCad 实时编辑电路设计**

一个 MCP 服务器，允许 MCP 兼容客户端（如 Claude Code）连接正在运行的 Altium Designer 会话，KiCad 与 EasyEDA Pro 作为可选后端。Altium 后端暴露约 650 个工具，覆盖原理图、PCB、元件库、工程与 design-agent 操作，通过 DelphiScript 轮询桥接与文件 IPC 实现对当前打开设计的实时读取与就地修改。附带 Altium 内状态窗口与本地 Web 仪表盘（设计审查、问题清单、交叉探针）。README 标注为实验性，部分工具可能导致 Altium 脚本引擎崩溃。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 约 650 个工具覆盖原理图、PCB、库、工程与审查操作
- DelphiScript 轮询桥 + 文件 IPC，AI 就地修改打开中的设计并实时可见
- 31 项 design-lint 审计检查与设计审查快照（单次调用合并多次读取）
- 12 种规范电路块自动分配 refdes 并布线

## 适用场景

- 让 Claude Code 从文字规格生成原理图到 Gerber 制造文件
- 对当前打开的 PCB/原理图做对话式设计审查与改错
- 批量查询网络连接关系与 BOM 信息
- 自动化元件放置、拼板与刚柔板设置

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: MCP server that lets an AI (or any MCP-compatible client) **interact with a live Altium Designer session**, with KiC
> L39: - `eda-agent` (Python, launched by your MCP client) sends commands via file-based IPC

## 星数曲线

```mermaid
xychart-beta
    title "salitronic/eda-agent 星数(近 25 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 362 --> 498
    line [373, 379, 382, 390, 392, 393, 401, 405, 406, 411, 418, 422, 429, 435, 441, 447, 454, 458, 468, 470, 475, 477, 479, 483, 487]
```

2026-11-18 373 → 2026-12-17 487（+114）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8b9452effaa2` · [字段定义](../../DATASET.md)*

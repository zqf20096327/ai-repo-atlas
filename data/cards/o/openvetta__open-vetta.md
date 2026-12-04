# openvetta/open-vetta

⭐ 564 · TypeScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/openvetta/open-vetta) · [官网](https://www.openvetta.com) · 组织维护 · 中文 README

**本地优先的开源桌面 AI agent 工作台，集成模型、文件与工具**

一个跨平台桌面 AI agent 应用：把模型（BYOK 接入各家 provider、OpenAI 兼容端点或本地推理）、项目文件、本地命令工具和可复用能力整合进单一工作区，可执行编码、文档、数据、研究等任务并产出真实文件。工具调用有权限边界，执行轨迹可回溯。提供 skills/MCP/插件/主题/SDK/CLI 多级扩展体系。源码 checkout 默认产出 lite 构建，不依赖官方后端；官方安装包可选启用账号/订阅/托管市场集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BYOK 接入 provider、OpenAI 兼容端点与本地推理
- 工具调用权限边界与可回溯的执行轨迹
- 五级扩展体系：Skill、MCP、Plugin、Theme、SDK/RPC/CLI
- Bun/TypeScript monorepo，含 CLI、iOS/Android 客户端与 Go IM 网关

## 适用场景

- 在本地环境中让 agent 处理编码、文档与数据任务
- 通过 skills/MCP/插件扩展 agent 的工作流程
- 构建并发布插件或插件市场
- 通过 IM 网关或移动端在桌面之外继续任务

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5:  An open-source desktop AI agent for real work — local-first, extensible, and under your control.
> L26: It is more than a chat interface: Vetta can inspect a workspace, use tools with visible permission boundaries, prod
> L35: |**Bring your own models**|Connect supported providers, OpenAI-compatible endpoints, or local inference through BYO

## 星数曲线

```mermaid
xychart-beta
    title "openvetta/open-vetta 星数(近 17 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 272 --> 590
    line [302, 298, 302, 301, 300, 299, 300, 299, 302, 463, 492, 508, 515, 517, 523, 544, 564]
```

2026-11-01 302 → 2026-12-04 564（+262）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `1bbc669857d1` · [字段定义](../../DATASET.md)*

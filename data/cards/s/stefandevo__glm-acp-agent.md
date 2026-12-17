# stefandevo/glm-acp-agent

⭐ 95 · TypeScript · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/stefandevo/glm-acp-agent) · [官网](https://www.npmjs.com/package/glm-acp-agent) · 个人维护 · 中文 README

**面向 ACP 兼容 IDE/客户端的 GLM Coding Plan 编码代理**

TypeScript 编写的 Agent Client Protocol（ACP）代理，通过 stdio 连接任意 ACP 兼容的 IDE 插件或 CLI，以 Z.AI / 智谱 GLM 模型（GLM-5.4/5.3/5 Turbo/4.7 等）为推理核心，流式返回文本与思维链。内置 10 个工具，覆盖文件系统、shell、Web 读取与图像分析，支持会话持久化/加载/分叉、逐会话切换模型、权限模式（default/accept_edits/bypass_permissions）、/goal 跨轮目标与 /usage 配额查询。明确仅为 GLM Coding Plan 构建，不走通用 Z.AI Open Platform API；文件读取限制在会话工作区内。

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

- 完整实现 ACP 协议（session/new、prompt、set_mode、set_model 等 13 个方法）
- 内置 10 个工具，agent 循环支持可配置的 GLM function-calling 轮数上限
- 会话持久化到本地目录，可 load/fork/resume；支持思维链流式展示
- 图像输入按模型走 Coding Plan 原生视觉或 Z.AI Vision MCP

## 适用场景

- 在 ACP 兼容 IDE 插件中用 GLM Coding Plan 驱动编码代理
- 让代理读写工作区文件、执行 shell 命令并读取网页
- 多会话管理：加载、分叉、恢复历史对话并中途切换模型

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: An Agent Client Protocol (ACP) agent written in TypeScript that uses the **Z.AI / Zhipu AI GLM** model family (GLM-5
> L5: The agent connects to any ACP-compatible IDE or client over **stdio**, streams responses back in real time, and can 
> L13: `glm-acp-agent` is intentionally built for the **Z.AI GLM Coding Plan**. It is not a general-purpose Z.AI Open Plat

## 星数曲线

```mermaid
xychart-beta
    title "stefandevo/glm-acp-agent 星数(近 11 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17"]
    y-axis "stars" 79 --> 96
    line [80, 81, 83, 84, 86, 88, 89, 92, 93, 94, 95]
```

2026-11-18 80 → 2026-12-17 95（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6bb4694154df` · [字段定义](../../DATASET.md)*

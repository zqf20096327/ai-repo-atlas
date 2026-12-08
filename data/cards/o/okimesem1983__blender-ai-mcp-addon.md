# okimesem1983/blender-ai-mcp-addon

⭐ 1,577 · MIT · 推送 2026-12-04 · [GitHub](https://github.com/okimesem1983/blender-ai-mcp-addon) · 个人维护 · 中文 README

**给 Blender 用户的 AI 助手插件：对话式场景操作与内置 MCP 服务器**

面向 Blender 4.2+（Windows x64）的插件，提供对话式 AI 助手：检查场景、创建对象、编辑材质、搜索资产并执行多步工作流，带可视化工作区（聊天、视口快照、审批、任务板）与内置 MCP 服务器。支持单助手或多智能体链（manager/worker/reviewer 顺序执行、复审与一次纠错机制），提供 21 个场景工具，含 execute_code 在内的 bpy 脚本能力。模型连接需用户自配；MIT 许可，独立项目，与 Blender 基金会无关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 21 个场景工具：创建/检查/编辑对象、视口截图、execute_code、导出场景
- 内置 MCP 服务器，OpenCode 等 MCP 客户端可通过认证本地端点连接
- 多智能体工作流：任务顺序执行、复审审批与一次纠错
- 支持 OpenAI、Claude、Gemini、OpenRouter、Ollama 及自定义端点

## 适用场景

- 让 AI 检查并解释当前 Blender 场景结构
- 通过对话创建产品展示布景并分配材质
- 从 Poly Haven/Sketchfab 搜索并导入合适资产
- 通过 OpenCode 等 MCP 客户端外部驱动 Blender 操作

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: **An AI assistant for Blender that can inspect your scene, build objects, edit materials, find assets and carry out 
> L31: |**Built-in MCP server**|Connect OpenCode and other clients supporting authenticated Streamable HTTP MCP.|
> L49: Supported connections include **OpenAI, Anthropic Claude, Google Gemini, OpenRouter, OpenCode Zen, Ollama and custo

## 星数曲线

```mermaid
xychart-beta
    title "okimesem1983/blender-ai-mcp-addon 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 72 --> 1713
    line [208, 878, 1577, 1577]
```

2026-12-05 208 → 2026-12-08 1,577（+1,369）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c3e752661d8e` · [字段定义](../../DATASET.md)*

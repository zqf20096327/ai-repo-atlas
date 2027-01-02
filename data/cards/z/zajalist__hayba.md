# zajalist/hayba

⭐ 14 · C++ · MIT · 推送 2026-12-27 · [GitHub](https://github.com/zajalist/hayba) · [官网](https://hayba.vercel.app) · 个人维护

**让 AI 助手检查与编辑 Unreal Engine 项目的 MCP 服务器与编辑器插件**

由 Unreal Engine 5.9 编辑器插件（C++）与 TypeScript MCP 服务器组成：服务器将工具调用转换为编辑器操作，插件读取场景、检查编辑器状态与所有权并返回结果。支持多智能体编辑器租约协调（同一资源被第二个 agent 访问时可见占用状态）、编辑审批流程与原生安全检查。Windows x64 安装包捆绑 Node 运行时与 MCP 服务器，可在编辑器内聊天或外接 Claude Code、Cursor 等客户端，支持托管 provider 或本地模型，采用 MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- TypeScript MCP 服务器将工具调用转换为编辑器操作
- 多 agent 编辑器租约机制避免资源操作冲突
- 编辑审批流程与原生安全检查（可自动应用/撤销）
- 支持托管 provider 或本地模型，API key 经 Windows 加密保存

## 适用场景

- 在 Unreal 编辑器内用自然语言查询关卡中的 actor
- 让 AI agent 计划、构建并验证 Unreal 世界
- 多个 agent 协作编辑同一项目时做所有权协调

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: The TypeScript MCP server translates tool calls into editor operations. The C++ plugin reads the current scene, che
> L20: Agent requests passing through the MCP server and native editor checks

## 星数曲线

```mermaid
xychart-beta
    title "zajalist/hayba 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-26", "2027-01-02"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-04 13 → 2027-01-02 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `6b5d37fbec56` · [字段定义](../../DATASET.md)*

# kitwright/unity-mcp

⭐ 46 · C# · MIT · 推送 2026-12-28 · [GitHub](https://github.com/kitwright/unity-mcp) · [官网](https://kitwright.dev/) · 组织维护 · 中文 README

**让 AI 编码助手直接操作 Unity Editor 的 MCP 服务器**

以 Unity Package 形式安装的 MCP 服务器，运行在 Unity Editor 内，向 Claude Code、Cursor、LM Studio、Windsurf、Codex、VS Code Copilot 等 AI 客户端暴露工具集，覆盖场景创建、脚本生成、运行时验证、输入模拟、性能分析与编辑器自动化。核心工具为 execute_code（内存内 C# 执行），默认启用安全检查与文件系统防护，支持 broker 模式保持重编译期间连接、core/full 两档工具暴露档位，以及一键写入 19 个客户端的 MCP 配置。仅限编辑器使用，不向构建后的游戏添加运行时组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- execute_code 内存内 C# 执行，配合默认开启的安全检查与文件系统防护
- 内置工具覆盖场景编辑、Play Mode 控制、输入模拟、截图比对与性能分析
- 一键为 19 个 MCP 客户端写入配置（Claude Code、Cursor、Codex 等）
- Hot Reload 引擎在 Windows Editor + Unity 6000.3 上经测试可热应用代码修改

## 适用场景

- 用自然语言一句话让 AI 助手在 Unity 中搭建游戏场景与逻辑
- 在 Play Mode 中由 AI 模拟键鼠输入并截图验证行为
- 为团队统一的 MCP 客户端配置生成 Unity 工作流 skill

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: KitWright MCP for Unity is an MIT-licensed Unity Editor MCP server that lets AI assistants like Claude Code, Cursor
> L89: Open the **Settings** tab if you need to adjust `execute_code` safety defaults or plugin debug logging.

## 星数曲线

```mermaid
xychart-beta
    title "kitwright/unity-mcp 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 41 --> 47
    line [42, 43, 44, 45, 46, 46]
```

2026-12-03 42 → 2027-01-01 46（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `07d9d3d82aae` · [字段定义](../../DATASET.md)*

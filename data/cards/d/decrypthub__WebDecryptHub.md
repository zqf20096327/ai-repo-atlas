# decrypthub/WebDecryptHub

⭐ 88 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/decrypthub/WebDecryptHub) · [官网](https://decrypthub.com/) · 组织维护 · 中文 README

**给 AI Agent 提供浏览器取证与 Web 逆向分析的 MCP/CLI 运行时**

以 MCP 服务器和 CLI 两种形式运行的工具运行时，向 Claude Code、Codex、Cursor 等客户端暴露 26+ 项工具：浏览器控制与全量抓包（导出 HAR）、按需加载的调试器（断点、单步、调用栈、发起栈追踪）、指纹 API 与反调试行为观测，并附带 Web 逆向工作流的 SKILL.md。要求 Node.js 24+ 与系统 Chrome/Edge 或可选安装的 CloakBrowser 内核；支持多 Agent 会话隔离；安全说明明确 `--root` 仅限制输出路径而非操作系统沙箱。自有代码 MIT 许可，内含修改版 js-reverse-mcp（Apache-2.0）。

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

- 26+ 项 MCP 工具：浏览器控制、抓包导出 HAR、指纹与反调试观测
- 按需加载调试器工具组（脚本检索、断点、单步、调用栈与发起栈追踪）
- 为 Claude/Codex/Cursor 等客户端生成 MCP 配置，多 Agent 会话隔离
- 预构建组件包覆盖 win32-x64/darwin-arm64/linux-x64

## 适用场景

- 让 AI Agent 打开网页并抓包分析网络请求来源
- 对站点做指纹采集与反调试行为观测
- 配合断点与调用栈工具做 JavaScript 逆向工作流

## 场景标签

`网络安全` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: 面向 **AI Agent** 的浏览器取证与逆向分析 MCP / CLI 运行时，把浏览器控制、全量抓包、调用栈溯源、源码检索、真实断点调试和指纹/反调试观测直接交给 Claude Code、Codex、Cursor 等客户端。
> L47: |`wdh mcp [选项]`|启动 stdio MCP 服务|

## 星数曲线

```mermaid
xychart-beta
    title "decrypthub/WebDecryptHub 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 80
    line [16, 29, 75, 75]
```

2026-12-28 16 → 2027-01-02 75（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8594c1812a98` · [字段定义](../../DATASET.md)*

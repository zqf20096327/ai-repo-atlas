# isuzu-shiranui/UnityMCP

⭐ 352 · C# · MIT · 推送 2026-12-21 · [GitHub](https://github.com/isuzu-shiranui/UnityMCP) · [官网](https://unity-mcp.shiranui-isuzu.dev/en/) · 个人维护

**让 AI 代理或终端通过 MCP 直接驱动 Unity Editor 的框架**

Unity Editor 自身作为 MCP 服务器，通过 Streamable HTTP 端点（仅绑定 127.0.0.1，全请求需 bearer token）向 MCP 客户端暴露工具，无需额外服务器进程或 Node/Python/.NET 运行时。提供 111 件工具（诊断、GameObject/场景/Prefab 编辑、渲染数值诊断、构建、C# 片段执行、输入模拟），并以原生二进制 CLI isuzu-unity-cli 走同一代码路径。工具通过 C# 静态方法加 [McpTool] 属性定义，支持 VCC/ALCOM 的 VPM 仓库安装。仅在 doctor/update 检查新版本时访问外部。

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

- Editor 内嵌 MCP 服务器，无需第二进程与额外运行时
- 111 件工具：诊断、场景编辑、渲染数值诊断、构建、输入模拟等
- [McpTool] 属性一步定义工具，自动生成 JSON Schema
- CLI 与 MCP 同一代码路径，安装脚本支持 Windows/macOS/Linux

## 适用场景

- 让 Claude Code/Cursor 等 agent 代为操作 Unity Editor 做场景编辑与构建
- 用数值方式诊断渲染问题而非仅靠截图猜测
- 编辑脚本后一键 recompile 收集错误并跑测试

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: Unity Editor 自身が MCP サーバーです。別プロセスは起動しません。MCP クライアントは、Editor が公開する Streamable HTTP エンドポイント `http://127.0.0.1:<port>/
> L15: - **MCP と CLI は同じコードパス**: CLI からも MCP クライアントと同じツールを、同じコードパスで呼べます。人が手で実行しても、スクリプトから呼んでも同じです。
> L17: Claude Code、Cursor、Codex、Gemini CLI、VS Code、Claude Desktop で動作を確認しています。ツールは C# の static メソッドに `[McpTool]` を付けるだけで定義

## 星数曲线

```mermaid
xychart-beta
    title "isuzu-shiranui/UnityMCP 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-11-30", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-23"]
    y-axis "stars" 344 --> 353
    line [345, 346, 347, 348, 350, 351, 352, 352]
```

2026-11-24 345 → 2026-12-23 352（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `286a2a74db6a` · [字段定义](../../DATASET.md)*

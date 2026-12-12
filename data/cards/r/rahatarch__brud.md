# rahatarch/brud

⭐ 45 · TypeScript · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/rahatarch/brud) · 个人维护

**把现有应用功能安全接入 AI 客户端的 MCP 控制层**

BrudOS 提供一个控制层，将应用已有函数包装为 AI 可调用的能力，无需重写代码。每个动作标记 allow/ask/block，变更操作在聊天中请求确认，危险操作被隐藏。内置输入校验、提示注入令牌拦截、日志密钥脱敏，第三方插件运行在 WebAssembly 沙箱中，本地运行不上传遥测。通过 @brud/mcp 桥接 Claude Desktop、Cursor 等支持 MCP 的客户端，也可经 API key 接任意模型。当前为 beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- allow/ask/block 三级风险规则与聊天内确认机制
- WebAssembly 沙箱隔离第三方插件，默认不授文件/网络/环境访问
- 本地运行，无云代理与遥测
- 提供 TypeScript、Rust、AssemblyScript 三语言包

## 适用场景

- 给已有应用加 AI 入口而不重写代码
- 控制 AI 只能执行我批准的操作，变更需聊天确认
- 让不受信插件在沙箱中运行保护本机数据

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L25: **BrudOS gives you that control layer out of the box.** Your existing code stays as it is. You decide what the AI c
> L130: |`@brud/mcp`|MCP bridge exposing BrudOS features to AI clients with risk rules and in-chat confirmations|
> L36: 3. **Connect any AI client.** Works with Claude Desktop, Claude Code, Cursor, Windsurf, or any MCP-compatible clien

## 星数曲线

```mermaid
xychart-beta
    title "rahatarch/brud 星数(近 5 点)"
    x-axis ["2026-11-13", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-12"]
    y-axis "stars" 43 --> 47
    line [44, 45, 46, 45, 45]
```

2026-11-13 44 → 2026-12-12 45（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `5e3a178303ca` · [字段定义](../../DATASET.md)*

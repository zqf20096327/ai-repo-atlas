# Rendeverance/toolfunnel

⭐ 41 · JavaScript · MIT · 推送 2026-11-16 · [GitHub](https://github.com/Rendeverance/toolfunnel) · 个人维护

**零依赖 MCP 工具网关：托管自建工具、精简暴露并前置策略门控**

一个零依赖的 MCP 与本地工具网关，位于 agent 与上游 MCP 服务器之间。功能包括：以 JSON 注册表托管任意语言脚本作为工具；转发并筛选上游 MCP 服务器工具；精简注册表仅展示简短工具摘要、按需拉取完整说明以降低 token 消耗；每次调用经 PreToolUse/PostToolUse 策略钩子门控且失败即拒绝；支持 JSON 文件、回环 Web UI 或 11 个 tf_* 元函数进行免重启配置；可将自身打包为 npx 安装的 npm 包；提供 wrap 命令在新旧 MCP 协议间双向翻译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 精简注册表：agent 只见工具摘要，完整说明按需获取以压缩上下文
- 服务端策略门：PreToolUse 可拦截调用，引擎出错时失败关闭
- 零代码构建自有 MCP 服务器并经 tf_pack 打包为 npm 包
- wrap 命令在新旧 MCP 协议时代之间透明双向翻译

## 适用场景

- 为 agent 聚合多个 MCP 服务器工具并控制上下文 token 开销
- 在切换客户端时保持统一的工具策略与钩子治理
- 无需 SDK 将已有脚本发布为 MCP 服务器
- 让新旧协议的 MCP 客户端与服务器互通

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L33: ToolFunnel is one small MCP server that sits between your agent and everything else:
> L38: 4. **Server-side policy gate** - every server-side execution path fires your PreToolUse / PostToolUse hooks inside 

## 星数曲线

```mermaid
xychart-beta
    title "Rendeverance/toolfunnel 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-15", "2026-11-20", "2026-12-06", "2026-12-09"]
    y-axis "stars" 37 --> 42
    line [38, 39, 40, 41, 41]
```

2026-11-10 38 → 2026-12-09 41（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `8bf2042abb25` · [字段定义](../../DATASET.md)*

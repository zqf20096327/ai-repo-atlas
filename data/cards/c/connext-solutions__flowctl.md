# connext-solutions/flowctl

⭐ 9 · TypeScript · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/connext-solutions/flowctl) · [官网](https://www.npmjs.com/package/@flowctl/cli) · 组织维护

**AI 探索、断言判定的确定性 Web 流程测试工具**

面向使用 AI 编码代理的 Web 应用开发者：测试分两步，快速模型（System 1）探索应用路径，预先编写的断言决定通过与否；通过的测试保存为 YAML 文件后可无模型回放，适用于本地与 CI。提供 MCP server（flowctl-mcp）供 Claude Code、Kiro、Codex 等 MCP 客户端调用。包含生产环境只读保护、QA- 前缀数据清理、凭据脱敏等安全机制。当前为早期预览版 v0.4，命令可能变更；探索阶段需要 System 1 API key，回放不需要。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 探索与判定分离：AI 只找路径，断言决定通过与否
- 通过的测试保存为 YAML，回放无 AI、可重复、零模型成本
- 提供 MCP server，可从编码代理端到端测试功能
- 生产环境禁止写入，日志与截图中隐藏密码/密钥

## 适用场景

- 为 Web 应用生成可复现的端到端测试并在 CI 中无模型回放
- 让 AI 编码代理写断言，flowctl 探索并保存测试
- 在预置 bug 的应用上用网络请求断言捕获页面看不出的问题

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Test your web app with an AI agent, without letting the AI decide whether the test passed.**
> L15: Once a test passes, flowctl saves it as a small YAML file. From then on it **replays with no AI at all**: fast, fre
> L55: It is an **early preview (v0.4)**: it works and is tested, but commands may still change. Run it only on apps and

## 星数曲线

```mermaid
xychart-beta
    title "connext-solutions/flowctl 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-18", "2026-12-20"]
    y-axis "stars" 6 --> 10
    line [7, 9, 9]
```

2026-12-03 7 → 2026-12-20 9（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `c52d2745a513` · [字段定义](../../DATASET.md)*

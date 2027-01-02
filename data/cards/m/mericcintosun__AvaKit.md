# mericcintosun/AvaKit

⭐ 13 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mericcintosun/AvaKit) · [官网](https://avakit.dev/) · 组织维护

**Web3 开发者的 Avalanche 应用脚手架与 MCP 工具包**

面向 Avalanche 链上开发的开源工具集：通过 create-avalanche-app 一条 npm 命令从九个模板生成 Next.js dapp，提供 @avakit/core（viem 客户端、钱包适配、部署助手）、@avakit/react 社交登录组件、@avakit/mcp 服务器与本地 devnet 仪表盘。生成的应用内置 CLAUDE.md/llms.txt/.cursor/rules 等 agent 上下文文件，MCP 服务器提供 11 个工具支持脚手架、部署、调用合约与读链状态，默认面向 Fuji 测试网并带消费限额与审计日志。当前为 0.x 预发布版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一条 npm 命令从 9 个模板生成可部署的 dapp，社交登录免种子短语
- @avakit/mcp 提供 11 个工具，支持 Claude Code/Cursor 脚手架、部署与调用合约
- Fuji 测试网默认免密钥，共享水龙头为首次交易注资
- 主网部署需三重确认，带消费限额与哈希链审计日志

## 适用场景

- 快速生成带社交登录的 NFT、ERC-20 等 Avalanche dapp
- 在 Claude Code/Cursor 中通过 agent 对话完成合约部署与铸币
- 本地启动 devnet 测试跨链消息与代币桥
- 搭建可供 AI agent 按 x402 协议付费调用的 API

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L12: Scaffold a social-login dapp, deploy-ready, with agent context baked in. One core, four surfaces. **No seed phrases
> L47: - **AI-native by default**: every generated app ships `CLAUDE.md`, `llms.txt`, and `.cursor/rules`, and `@avakit/mc
> L60: |`@avakit/mcp`|MCP server: scaffold, deploy, call contracts (for example mint), and read Avalanche from Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "mericcintosun/AvaKit 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-04 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0645f0e7d38c` · [字段定义](../../DATASET.md)*

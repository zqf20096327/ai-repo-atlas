# langchain-ai/macaw-design-system

⭐ 17 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/langchain-ai/macaw-design-system) · 组织维护

**LangChain 产品套件的共享 UI 设计系统，含组件与 agent 脚手架 CLI**

LangChain 官方的共享设计系统，包含 React 组件库（@langchain/macaw-components）、框架无关的主题令牌包（@langchain/macaw-tokens）与 CLI（@langchain/macaw-cli），三者统一版本发布。组件样式表内置 Inter、Fira Code 字体与深色主题开关，提供 Tailwind v4 预设映射。面向使用 LangChain 产品的开发者与编码 agent：CLI 提供 init、components、search、inspect 等命令用于组件发现与 agent 脚手架。要求 React 19 与 Node 26 以上，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个 npm 包（组件/令牌/CLI）统一版本随 Nx 发布
- CLI 支持组件搜索、JSON 检查与 agent 技能初始化
- 令牌包提供 tokens.css 与 tokens.json 两种格式供工具链读取
- 内置深色主题与可选 Tailwind v4 预设

## 适用场景

- 在 LangChain 产品栈中复用统一 UI 组件与主题令牌
- 让编码 agent 通过 CLI 检索和检查可用组件
- 仅需主题令牌时做无组件的轻量集成

## 场景标签

 · 领域:前端开发/设计系统

## 证据(README 行号)

> L7:  The shared UI & Design foundation for the LangChain product suite.
> L18: Welcome to Macaw, LangChain’s design system! The name is a nod to our original 🦜🔗 logo. The macaw’s varied colors r

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/macaw-design-system 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-09", "2026-12-18", "2026-12-25", "2027-01-01"]
    y-axis "stars" 12 --> 18
    line [13, 14, 15, 16, 17, 17]
```

2026-12-02 13 → 2027-01-01 17（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b9f790f2d2d2` · [字段定义](../../DATASET.md)*

# caretive-ai/project-careti

⭐ 48 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/caretive-ai/project-careti) · [官网](https://careti.ai) · 组织维护

**兼容 Cline 配置的 VS Code AI 编码代理扩展**

基于 Cline 的 VS Code 编码代理扩展：直接沿用现有 Cline 设置与账号，支持 31 个 provider、315 个模型，并提供 Cline/Careti 双模式切换。新增消息队列、ESC 取消、CLI Agent/Chatbot 模式、角色（Persona）系统，以及 Cline 未覆盖的模型接入（GLM-4.7、HyperCLOVA X、Solar Pro/Mini、BizRouter）。提供 /init 上下文生成、.agents/.users 双目录镜像、图像/文档工具；桌面版基于 Tauri 可独立运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容 Cline 设置与账号，可随时切回 Cline 模式
- 支持 31 个 provider、315 个模型，含 GLM-4.7/HyperCLOVA X/Solar 等扩展模型
- 消息队列、CLI Agent/Chatbot 模式与角色系统
- /init 自动生成上下文，.agents/.users 双目录 1:1 镜像

## 适用场景

- 已用 Cline 的开发者想保留原配置并尝试更多模型
- 通过 VS Code 内的代理执行计划/执行工作流编写代码
- 需要为纯文本模型补充图像生成与分析、文档读取能力
- 在没有 VS Code 的环境下用 Tauri 桌面版独立运行代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L37:  Use your Cline settings as-is, with more features, 315 models, free monthly credits
> L64: ## 🔄 Cline Compatible + Extended
> L69: - 31 providers, 315 models supported

## 星数曲线

```mermaid
xychart-beta
    title "caretive-ai/project-careti 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-15", "2027-01-02"]
    y-axis "stars" 46 --> 49
    line [47, 48, 48]
```

2026-12-04 47 → 2027-01-02 48（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `84a1a757f382` · [字段定义](../../DATASET.md)*

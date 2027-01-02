# evoelsewhere/evo-harness

⭐ 19 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/evoelsewhere/evo-harness) · [官网](https://evoelsewhere.asia) · 组织维护

**本地优先的 AI agent 桌面工作台：agent 写码、研究与自动化**

开源桌面应用，含两个共用同一引擎的面：Evo Harness 给 agent 提供工作台（文件、终端、浏览器、git、桌面应用与 Office 文档），Evo Mates 提供常驻 AI 队友的频道式协作界面（角色、日程、复会、复盘沉淀技能）。用户自带任意模型（托管/云/本地），凭证存本地 keychain；支持 MCP 连接应用、按回合审批与回滚、子代理与插件。Apache 2.0，Windows/macOS/Linux 安装包，亦可从源码构建或使用 evo CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 桌面工作台：文件、终端、浏览器、git、桌面应用与 Office 文档一站式操作
- 自带浏览器的页面卡片控制（点击/输入/上传/抓取网络与控制台，批量至 20 步）
- 任意模型接入，凭证本地保存，含审批模式、每回合检查点与花费上限
- evo CLI 可被支持 Agent Client Protocol 的编辑器（Zed/JetBrains）作为后端

## 适用场景

- 让 agent 在本地项目里读代码、改文件、跑测试并汇报改动
- 用常驻 AI 队友团队分工执行发布、内容、销售等例行工作
- 通过 MCP 把 GitHub、Notion、Microsoft 365 等服务接给 agent 使用
- 在编辑器中以 evo acp 将 Evo 作为 agent 后端

## 场景标签

`多智能体` `编码 Agent` `浏览器自动化` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5:  **Evo** is an open-source desktop app with two faces on one engine.
> L6:  **Evo Harness** gives your agents a real workbench: files, terminal, browser,
> L65: - **Any model.** Hosted, cloud or local providers, with models, limits, prices
> L159: |**Official MCP servers**|GitHub, Notion, Linear, Atlassian, Sentry, Stripe, Supabase and 20+ more, straight to th

## 星数曲线

```mermaid
xychart-beta
    title "evoelsewhere/evo-harness 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-12-04 17 → 2027-01-02 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0da7bc6b26c8` · [字段定义](../../DATASET.md)*

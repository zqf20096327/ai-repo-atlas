# TBDengTa/tarness

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/TBDengTa/tarness) · 组织维护 · 中文 README

**开源 AI Agent 桌面工作台：插件化内核装下多引擎与 Agent 团队**

由唐博科技开发的开源桌面应用，基于 Cordis 插件内核与 Electron 多窗口工作台，将模型接入、多引擎路由、子 Agent 团队、无限画布、常驻 Bots、设计模式、技能/插件市场与工程工具（终端、沙箱、Git/SSH、diff 审查）整合于一体。支持 DeepSeek、OpenAI、Anthropic 等主流服务商接入及自定义中转端点，内置 OFM 网关统一管理账号与渠道。Windows 提供安装包，三平台可源码构建；上游基于 MIT 项目，新代码采用 Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多引擎自动路由：模型按能力探测分派到原生或外部引擎，会话中切换可交接上下文
- 子 Agent 独立上下文与隔离执行，Agent 团队跨引擎并行分工并实时观测 token 用量
- 常驻 Bots 由 GitHub/Linear/Slack/webhook/定时事件自动派发
- 无限画布覆盖文生图、图生视频与音乐，内置 1,278 条提示词，可经 MCP 由 Agent 直接操作

## 适用场景

- 在单一桌面应用中管理多个模型服务商的 API 接入与余额
- 用 Agent 团队把任务拆分到不同引擎并行执行
- 通过 GitHub issues/PR 或定时任务自动触发常驻 Bot 处理事务
- 在节点画布上完成从提示词到图片、视频、音乐的生成流程

## 场景标签

`AI 助手` `多智能体` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L9: Tarness is an open-source AI Agent desktop workbench by Hebei Tangbo Technology (唐博科技). Built on an "everything is a
> L17: - **Models in one step.** Pick from DeepSeek, OpenAI, Anthropic, Google, Kimi, MiniMax, Qwen, OpenRouter and other 
> L40: **Requirements**: Node.js `^24.22.3` or `>=26.13.1`, pnpm 11 (run `corepack enable` to enable it automatically).

## 星数曲线

```mermaid
xychart-beta
    title "TBDengTa/tarness 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `8def01a69a23` · [字段定义](../../DATASET.md)*

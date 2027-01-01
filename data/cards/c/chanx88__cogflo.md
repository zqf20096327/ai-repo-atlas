# chanx88/cogflo

⭐ 68 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/chanx88/cogflo) · [官网](https://dcc123456.github.io/cogflo/) · 个人维护 · 中文 README

**面向浏览器用户的 AI 自动化扩展：自然语言操控网页**

Chrome/Firefox 浏览器扩展，将自然语言浏览器 Agent、可视化工作流编辑器（56 种 block）、定时任务（cron）和面向编码 Agent 的 MCP 服务器组合在一起。在真实浏览器中运行，使用现有标签页与登录态；支持任意 OpenAI 兼容端点，提供 Chat/Read-only/Semi-auto/Full auto 四级自主度控制，密码经 get_secret 本地填充、不发给模型。安装需 Chrome 116+ 或 Firefox 128+，数据以文件形式存本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 侧边栏 Agent 读取页面并执行点击、填表、滚动、切换标签等操作
- 56 种 block 的可视化工作流编辑器，支持录制与 AI 生成
- 本地 OCR（Tesseract.js）构建变体与离线验证码识别
- MCP 本地接入，允许 Claude Code 等编码 Agent 驱动真实 Chrome

## 适用场景

- 用自然语言让浏览器代走完整的下单或配置流程
- 定时执行网页任务并把结果推送到飞书群
- 把重复操作沉淀为 Skills 一键复用
- 让编码 Agent 通过 MCP 操控本机 Chrome 完成网页操作

## 场景标签

`浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: **Cogflo is an AI browser-automation extension for Chrome and Firefox.**
> L22: Open the side panel, ask in plain language, and Cogflo reads the page
> L194: > The model must support **function calling** (tool use). Without it the

## 星数曲线

```mermaid
xychart-beta
    title "chanx88/cogflo 星数(近 5 点)"
    x-axis ["2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 64 --> 69
    line [65, 66, 67, 68, 68]
```

2026-12-25 65 → 2027-01-01 68（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `60380112896e` · [字段定义](../../DATASET.md)*

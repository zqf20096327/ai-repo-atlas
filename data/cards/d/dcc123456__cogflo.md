# dcc123456/cogflo

⭐ 63 · TypeScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/dcc123456/cogflo) · [官网](https://dcc123456.github.io/cogflo/) · 个人维护 · 中文 README

**给浏览器操作者的自然语言 AI 自动化扩展（Chrome/Firefox）**

面向 Chrome/Firefox 的 AI 浏览器自动化扩展（前身 Browser Copilot），在用户真实浏览器与登录会话中运行：侧边栏自然语言 Agent 可读取页面并执行点击、填表、滚动、切标签等操作；另有 56 种 block 的可视化工作流编辑器、定时任务、技能、工作流市场和面向编码 Agent 的 MCP 桥接。模型接入采用 OpenAI 兼容端点预设计，要求所选模型支持 function calling。数据保存在本机，提供四档自主级别（Chat/只读/半自动/全自动）控制危险动作确认。安装为浏览器扩展加载方式，不经过应用商店签名。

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

- 自然语言侧边栏 Agent 在真实浏览器中执行点击/填表/滚动/切标签
- 56 种 block 的可视化工作流编辑器与定时任务（once/daily/weekly/cron）
- 支持任意 OpenAI 兼容端点，内置 DeepSeek/Ollama/硅基流动等预设
- 四档自主级别与本地密码填充（get_secret 不暴露给模型）

## 适用场景

- 用自然语言让 Agent 代为完成整页结账或配置流程
- 把重复操作录制/生成为工作流并定时运行
- 让 Claude Code 等编码 Agent 通过 MCP 驱动真实 Chrome
- 将结果推送到飞书/Lark 群或远程指令执行任务

## 场景标签

`浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: **Cogflo is an AI browser-automation extension for Chrome and Firefox.**
> L194: > The model must support **function calling** (tool use). Without it the
> L205: - 💬 **Chat** — pure conversation; no reading or acting on the page (cheapest).

## 星数曲线

```mermaid
xychart-beta
    title "dcc123456/cogflo 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 62 --> 64
    line [63, 63]
```

2026-12-21 63 → 2026-12-23 63（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `65b0348143c1` · [字段定义](../../DATASET.md)*

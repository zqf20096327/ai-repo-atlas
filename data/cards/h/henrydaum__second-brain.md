# henrydaum/second-brain

⭐ 712 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/henrydaum/second-brain) · 个人维护

**自托管的类操作系统 AI agent，插件化扩展自身能力**

以微内核架构构建的自托管 AI agent：约 1.03 万行标准库 Python 的内核负责安全策略，其余功能全部是插件（agent 循环、对话存储、模型后端、浏览器、终端与 Web 前端）。内置 Chat 页面、文件管理器与浏览器，用户可在对话中让 agent 研究并编写新插件、热加载页面与小应用；共享浏览器让用户可随时接管；敏感操作默认需确认，无人值守时自动拒绝。零第三方依赖、无 pip/npm 安装，通过 git clone 源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 微内核 + 插件架构，插件保存即热加载、删除即干净卸载
- 共享真实 Chrome 浏览器，用户可随时接管并让 agent 继续
- 对话式让 agent 自行编写并测试新插件与页面
- 单调用链安全策略：free/ask/never 三级判定，约 550 个测试固定内核行为

## 适用场景

- 自托管一个可扩展插件的个人 AI 助手
- 让 agent 自主完成浏览器自动化与后台定时任务
- 通过手机（Tailscale + 主屏幕添加）远程使用本地 agent
- 作为插件框架嵌入游戏、机器人或网站后端

## 场景标签

`浏览器自动化` `AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Second Brain is a self-hosted AI agent built like an operating system. This GitHub repository comes with two parts: 
> L13: **A browser you share with your agent.** The agent browses in a real Chrome on your computer, and you can watch the
> L107: - **A microkernel.** The kernel is about 10,300 lines of standard library Python. Everything else is a plugin in `

## 星数曲线

```mermaid
xychart-beta
    title "henrydaum/second-brain 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 692 --> 710
    line [693, 694, 695, 696, 698, 701, 704, 705, 706, 707, 709, 709]
```

2026-12-04 693 → 2027-01-02 709（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `12bc48d9fdd3` · [字段定义](../../DATASET.md)*

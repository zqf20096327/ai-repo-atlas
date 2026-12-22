# InDate/devharness

⭐ 21 · TypeScript · MIT · 推送 2026-11-26 · [GitHub](https://github.com/InDate/devharness) · 个人维护

**给 AI 助手接上 Chrome 调试能力的 MCP 服务器**

devharness 是一个 MCP 服务器，通过 Chrome DevTools Protocol 驱动 Chrome 与 Node.js：为 AI agent 提供独立临时配置的浏览器窗口，支持打开应用、点击填表、读取控制台错误与开发服务器日志、设置断点并检查变量。它可启动/重启开发服务器并监视端口，把操作步骤存为可回放的序列，导出为 Playwright/Puppeteer 测试，并提供 bench 面板让用户标注元素与截图反馈。安装依赖 Chrome 与 Node.js 18+，通过 Claude Code 插件、npx 或源码构建使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 断点调试：行断点、条件断点、DOM/事件断点，支持 Chrome 与 --inspect 的 Node.js 同时调试
- 操作序列可保存回放，并导出为 Playwright 或 Puppeteer 测试
- bench 面板：点击元素并附截图标注，自动记录 selector 与源文件
- 开发服务器端口监视，服务器挂掉时阻止浏览器操作以免误报

## 适用场景

- 让 AI agent 打开 localhost 应用并验证表单、按钮等功能
- 让 agent 读取控制台与服务端日志自行定位并修复 bug
- 记录复现 bug 的步骤序列，修复后自动重放验证
- 用户通过标注面板把难以描述的界面问题指给 agent

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L104: devharness is an MCP server that drives Chrome
> L72: You need **Google Chrome** installed in its usual place and **Node.js 18** or

## 星数曲线

```mermaid
xychart-beta
    title "InDate/devharness 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-09", "2026-12-22"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-11-23 19 → 2026-12-22 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `65b41f1b89a3` · [字段定义](../../DATASET.md)*

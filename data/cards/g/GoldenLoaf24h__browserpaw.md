# GoldenLoaf24h/browserpaw

⭐ 43 · TypeScript · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/GoldenLoaf24h/browserpaw) · [官网](https://chromewebstore.google.com/detail/browserpaw/kdghgnagnmhiajodpddfjelnfcdmdkac) · 个人维护 · 中文 README

**让 AI Agent 经本地桥接操控真实 Chrome 会话的 CLI 与扩展**

BrowserPaw 由 Chrome Web Store 扩展与 npm CLI 组成，通过 Native Messaging 本地回环桥（com.browserpaw.nativehost）让具备 shell 能力的 AI Agent 控制用户日常桌面 Chrome/Chromium 配置，复用已有登录、Cookie 与扩展，无需另起 headless 浏览器。Agent 读取标准 SKILL.md 后执行 browserpaw 命令，收到 JSON/文本回执或截图、trace 文件路径。支持工具栏即时暂停、最多 64 个主机名的黑白名单、默认诊断信息脱敏、21 个只读站点工作流市场与本地自学习工作流。要求 Node.js 22.6+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Native Messaging 本地桥复用真实 Chrome 登录态、Cookie 与扩展
- 提供标准 Agent Skill（SKILL.md）与统一 browserpaw CLI，输出紧凑 JSON 回执
- 工具栏即时暂停、64 主机黑白名单、网络诊断默认脱敏
- 提供 DeepSeek Harness、Hermes、Claude Code、ChatGPT/Codex 四个官方客户端插件

## 适用场景

- 让 AI Agent 操作我已登录的 Chrome 完成网页任务，而不用重新登录
- 按站点黑白名单限制 Agent 可访问的域名
- 用 recipe record 录制站点工作流并回放
- 在无网/离线环境下以 unpacked 扩展方式使用

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L29: BrowserPaw gives any shell-capable AI Agent fast, deterministic command-line control of your everyday desktop Chrom
> L31: The Agent reads the standard BrowserPaw Agent Skill, runs compact `browserpaw` CLI commands over an authenticated l

## 星数曲线

```mermaid
xychart-beta
    title "GoldenLoaf24h/browserpaw 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-25", "2026-12-07"]
    y-axis "stars" 36 --> 44
    line [37, 41, 43, 43]
```

2026-11-07 37 → 2026-12-07 43（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `36fbd723cef2` · [字段定义](../../DATASET.md)*

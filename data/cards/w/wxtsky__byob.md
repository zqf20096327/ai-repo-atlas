# wxtsky/byob

⭐ 150 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/wxtsky/byob) · [官网](https://github.com/wxtsky/byob) · 个人维护

**本地 MCP 服务器：让 AI 编码工具直接操控你已登录的 Chrome**

byob 由 Chrome MV3 扩展、本地桥接与 MCP 服务器三部分组成，通过 Chrome Native Messaging 让 Claude Code、Codex、Gemini CLI、Cursor 等 MCP 客户端控制用户日常使用的真实浏览器（保留登录态）。提供约 20 个浏览器工具：快照/点击/填表/截图/读取内容、Cookie 与存储读写、带登录态的 fetch、网络拦截与录屏等；扩展工具经 browser_enable_tools 按需开启。通过 curl 脚本或 git clone+bun 安装，setup 交互式完成构建与 MCP 注册；与远程调试端口方案相比无需开放调试端口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Native Messaging 扩展控制已登录的真实 Chrome，无需开放远程调试端口
- 提供浏览器快照/点击/填表/截图/Cookie/带登录态 fetch 等约 20 个 MCP 工具
- 支持将标签页交还给用户完成登录/验证码后继续执行
- 网络流量记录/拦截/模拟与标签页录制为 webm 视频

## 适用场景

- 让 AI 编码工具读取和操作我已登录的网页（如 Twitter、Gmail）
- 自动化填写带登录态的表单并提交
- 抓取浏览器 Cookie 供 curl/脚本使用
- 调试网页时记录流量或录制页面操作视频

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: byob is a local MCP server that lets AI coding tools (Claude Code, Codex, Gemini CLI, Cursor, …) directly control *
> L156: Setup registers Claude Code, Codex CLI and Gemini CLI for you. Any other tool
> L223: |Tool|What it does|

## 星数曲线

```mermaid
xychart-beta
    title "wxtsky/byob 星数(近 6 点)"
    x-axis ["2026-11-17", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-15", "2026-12-16"]
    y-axis "stars" 144 --> 152
    line [145, 149, 150, 151, 150, 150]
```

2026-11-17 145 → 2026-12-16 150（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d10db1f4f971` · [字段定义](../../DATASET.md)*

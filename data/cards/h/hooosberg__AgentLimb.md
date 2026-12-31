# hooosberg/AgentLimb

⭐ 112 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/hooosberg/AgentLimb) · [官网](https://agentlimb.com/) · 个人维护 · 中文 README

**让任意 MCP 客户端控制本机 Chrome 多后台标签页的本地桥**

MIT 开源的 Chrome 扩展（Chrome Web Store 上架，5.0★）加 100% 本地运行的 MCP 桥（127.0.0.1），让任何 MCP 客户端操控用户已登录的真实 Chrome：多后台标签并发操作、多 Profile 路由、无 OS 弹窗的后台文件上传、网络/控制台捕获、17 个内置工具，一次调用最多批量 20 个动作。支持 Windows/macOS/Linux 与 Chrome/Edge/Brave/Arc。安装可用 Web Store 一键装或开发者模式加载离线 zip，本机 host 需 Node.js ≥18 跑 install.sh 脚本；授权采用 30 分钟一次性 intake 窗口机制。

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

- 后台多标签并发控制且不抢前台焦点，保留 cookies/会话/扩展
- 原生后台静默文件上传（upload_file），无 OS 文件对话框
- 多 Chrome Profile 同时路由，17 个工具含网络与控制台捕获
- SSE 长连接推送架构，零 npm 运行时依赖，零遥测

## 适用场景

- 让 AI agent 用我日常登录的浏览器自动填表和批量上传内容
- 同时操控多个 Chrome Profile 做批量工作流
- 抓取页面网络请求与控制台日志辅助调试

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: **AgentLimb is a cross-platform, MIT open-source Chrome extension + 100% local MCP bridge (`127.0.0.1`) that lets a
> L21: - **MIT Open Source & 100% Local**: Standard OSI MIT license (safe for personal and commercial use), zero cloud rel

## 星数曲线

```mermaid
xychart-beta
    title "hooosberg/AgentLimb 星数(近 14 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-26", "2026-12-28", "2026-12-31"]
    y-axis "stars" 94 --> 113
    line [95, 96, 97, 98, 99, 101, 102, 103, 104, 105, 107, 108, 109, 112]
```

2026-12-01 95 → 2026-12-31 112（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `dbfa181846c1` · [字段定义](../../DATASET.md)*

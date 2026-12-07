# hooosberg/AgentLimb

⭐ 98 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/hooosberg/AgentLimb) · [官网](https://agentlimb.com/) · 个人维护 · 中文 README

**让 MCP AI agent 控制真实 Chrome 多后台标签的扩展+本地桥**

由 Chrome 扩展（Chrome Web Store 上架）与运行在 127.0.0.1 的本地 MCP 桥组成，使任何支持 MCP 的 AI 客户端控制用户已登录的真实 Chrome 浏览器。机制上通过焦点模拟与自动静音在后台标签组内并发操作多个标签、不抢占前台焦点，提供 17 个原生工具（网络捕获、控制台日志、JS eval、无障碍树读取、批量动作等）与静默后台文件上传；零 npm 运行时依赖，支持 Windows/macOS/Linux 及 Chrome/Edge/Brave/Arc，MIT 许可。需 Node.js ≥18 运行本地 host，Windows 下解压路径须为纯 ASCII。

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

- 17 个原生 MCP 工具：网络/控制台捕获、JS eval、无障碍树、browser_batch 单次最多 20 个动作
- 后台多标签并发控制（焦点模拟+自动静音），不抢占前台焦点
- 原生后台静默文件上传 upload_file，无 OS 文件对话框
- 多 Chrome profile 路由，最多同时连接 6 个 MCP host

## 适用场景

- 让 AI agent 复用我日常登录态完成网页表单填写与内容发布
- 批量上传素材到多个后台标签而无需弹出文件选择框
- 在多浏览器配置间路由 agent 任务并保留前台阅读不被打扰

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: **AgentLimb is a cross-platform, MIT open-source Chrome extension + 100% local MCP bridge (`127.0.0.1`) that lets a
> L22: - **Multi-Profile Routing + Complete 17-Tool Native Set**: Control multiple Chrome profiles simultaneously via the 

## 星数曲线

```mermaid
xychart-beta
    title "hooosberg/AgentLimb 星数(近 21 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 52 --> 102
    line [56, 64, 67, 68, 69, 71, 75, 77, 78, 81, 80, 82, 83, 86, 90, 92, 94, 95, 96, 97, 98]
```

2026-11-07 56 → 2026-12-07 98（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `decd7d83a1bf` · [字段定义](../../DATASET.md)*

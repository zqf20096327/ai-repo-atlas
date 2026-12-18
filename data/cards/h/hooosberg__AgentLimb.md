# hooosberg/AgentLimb

⭐ 104 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/hooosberg/AgentLimb) · [官网](https://agentlimb.com/) · 个人维护 · 中文 README

**让任意 MCP 客户端控制真实 Chrome 多标签页的本地桥**

由 Chrome 扩展与本地 MCP host（127.0.0.1）组成的浏览器控制桥：AI 代理经 stdio MCP 发起工具调用，host 经 SSE/POST 与扩展通信，在后台标签组中并发操作多个标签页与多个 Chrome profile，支持原生静默文件上传、网络请求与控制台捕获、无障碍树读取、批量动作（单次最多 20 步）。MIT 许可、零 npm 运行时依赖，仅用 Node 内置模块。授权通过复制连接提示在 30 分钟窗口内完成首次信任。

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

- 17 个原生工具：JS 执行、网络/控制台捕获、无障碍树读取、批量调用
- 后台多标签并发与多 Chrome profile 路由，不抢占前台焦点
- 原生静默文件上传（upload_file），无需系统文件对话框
- 100% 本地运行，零云中继、零遥测、零 npm 运行时依赖

## 适用场景

- 让 Claude Code / Cursor 等 MCP 客户端操作我日常登录的 Chrome
- 批量内容发布与表单填写中的静默多文件上传
- 多标签页并行自动化任务而不用切换窗口

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: **AgentLimb is a cross-platform, MIT open-source Chrome extension + 100% local MCP bridge (`127.0.0.1`) that lets a
> L21: - **MIT Open Source & 100% Local**: Standard OSI MIT license (safe for personal and commercial use), zero cloud rel

## 星数曲线

```mermaid
xychart-beta
    title "hooosberg/AgentLimb 星数(近 17 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 78 --> 106
    line [81, 80, 82, 83, 86, 90, 92, 94, 95, 96, 97, 98, 99, 101, 102, 103, 104]
```

2026-11-19 81 → 2026-12-18 104（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `cc9fff13d529` · [字段定义](../../DATASET.md)*

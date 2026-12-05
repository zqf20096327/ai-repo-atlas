# hooosberg/AgentLimb

⭐ 96 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/hooosberg/AgentLimb) · [官网](https://agentlimb.com/) · 个人维护 · 中文 README

**给 MCP AI 代理提供浏览器多标签后台控制的本地桥接扩展**

由 Chrome 扩展与本地 MCP 桥接（127.0.0.1）组成的工具：让任何支持 MCP 的 AI 客户端控制用户真实登录的 Chrome 浏览器。支持后台多标签并发操作（焦点仿真，不抢占前台）、多 Chrome Profile 路由（browser 参数）、无系统弹窗的后台文件上传、网络/控制台捕获、17 个内置工具及单次最多 20 个动作的批量调用。零 npm 运行时依赖，仅用 Node 内置模块；扩展可从 Chrome Web Store 安装或离线 zip 加载，支持 Windows/macOS/Linux 与 Chrome/Edge/Brave/Arc。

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

- 后台多标签并发控制，焦点仿真不抢占前台
- 原生后台文件上传（upload_file），不弹 OS 文件对话框
- 多 Chrome Profile 路由与 17 个原生工具（含 browser_batch 20 动作批量）
- 100% 本地：零云中继、零遥测、零 npm 运行时依赖

## 适用场景

- 让 AI 代理用我已登录的浏览器自动填表和批量上传文件
- 同时操作多个 Chrome Profile 做内容发布流程
- 在不干扰我浏览的情况下让代理在后台标签页工作

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: **AgentLimb is a cross-platform, MIT open-source Chrome extension + 100% local MCP bridge (`127.0.0.1`) that lets a
> L18: - **MIT Open Source & 100% Local**: Standard OSI MIT license (safe for personal and commercial use), zero cloud rel

## 星数曲线

```mermaid
xychart-beta
    title "hooosberg/AgentLimb 星数(近 21 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05"]
    y-axis "stars" 52 --> 100
    line [58, 56, 64, 67, 68, 69, 71, 75, 77, 78, 81, 80, 82, 83, 86, 90, 92, 94, 95, 96, 96]
```

2026-11-02 58 → 2026-12-05 96（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `cb195fcf7e3f` · [字段定义](../../DATASET.md)*

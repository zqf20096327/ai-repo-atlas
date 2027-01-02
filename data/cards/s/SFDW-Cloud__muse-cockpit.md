# SFDW-Cloud/muse-cockpit

⭐ 7 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/SFDW-Cloud/muse-cockpit) · 个人维护 · 中文 README

**Muse 桌面端多账号沙箱与 AI MCP 批量调度控制台**

面向官方 Muse Windows 桌面客户端（Muse.Root）的本地控制台：实现多账号进程级沙箱隔离、独立代理路由与出口 IP 校验、两阶段后台协议登录、1:1 原生窗口内嵌群控与本地文件直传。核心机制是通过 MCP 网关（Streamable HTTP + Stdio）暴露 4 个状态资源与 39 个工具，自动识别本机 17 款 AI 客户端/CLI 并写入其 MCP 配置，供外部 AI 编排调度。仅支持 Windows，便携版与源码两种运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 MCP 网关提供 4 个结构化资源与 39 个模块化工具
- 自动识别 17 款本机 AI 客户端/CLI 并一键写入 MCP 配置，修改前自动备份
- 多协议代理导入与出口 IP 启动前强制校验防泄漏
- 零轮询多实例事件唤醒与审批弹窗透传机制

## 适用场景

- 多账号并行管理 Muse 桌面端并批量群发消息与文件
- 让 Claude Code/Cursor 等本地 AI 通过 MCP 批量调度多个桌面实例
- 为每个账号实例绑定独立代理并校验出口 IP
- 后台免手工完成多账号登录与凭证快照备份还原

## 场景标签

`GUI 自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Muse Cockpit** 是专为 **官方 Muse Windows 电脑桌面端（`Muse.Root` 原生客户端，非网页套壳）** 打造的多账号沙箱隔离、独立代理路由、1:1 原生窗口内嵌操控与 **AI Agent（M
> L40: MCP 是 Muse Cockpit 最核心的自动化底座。通过将所有原生 Muse 桌面端实例抽象为**纯结构化 JSON 状态资源**与**39 个原子化控制工具**，任何支持 MCP 的本地 AI（如 Antigravity、
> L49: ### 2. 毫秒级自动识别本机 17 款 AI 工具与无损一键接入

## 星数曲线

```mermaid
xychart-beta
    title "SFDW-Cloud/muse-cockpit 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 8
    line [3, 6, 7, 7]
```

2026-12-26 3 → 2027-01-02 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a418c567bff3` · [字段定义](../../DATASET.md)*

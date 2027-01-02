# Hauswright/haus

⭐ 3 · JavaScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Hauswright/haus) · [官网](https://hauswright.com) · 个人维护

**给小团队/机构本地核验 AI 操作与结果的工作记录工具**

本地优先的 Apache-2.0 开源桌面应用，让用户与其 AI 应用（Claude、Gemini 或任何支持 MCP 的应用）共享一个房间：消息、任务板与需签名的计划。每个 AI 获得可撤销的独立密钥与固定 key mark；工作历史为逐条链接、由本机密钥签名的记录，可导出供他人用 npm run verify:record 核验。Windows 提供安装包，Linux 从源码构建，macOS 尚不能启动；记录仅存本机，默认无出站调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 签名的链式工作历史，可导出并由 npm run verify:record 核验
- 每个 AI 独立可撤销密钥与固定 key mark 标识
- 首次运行选择 Institution（插件关闭）或 Everyday 模式，仅拥有者可更改
- 本地监听 127.0.0.1:4317，零出站调用（除非主动启用 Claude API 或 --remote）

## 适用场景

- 小团队与 AI 协作时留存谁做了什么、谁批准的签名记录
- 机构核验一份可交给他人检查的工作历史导出文件
- 在本地为多个 AI 应用分配并随时撤销访问密钥

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L11: **Where v0.4.3 is today:** the start of that, not all of it. Haus is a free, open-source (Apache-2.0) app on your o
> L20: |**Work history**|A work record on your PC (Security tab). Each entry links to the one before, the newest is signed
> L55: |**Ports & network**|Listens on this computer only: port 4317 on `127.0.0.1` and `::1` (`HAUS_PORT` overrides). Hom

## 星数曲线

```mermaid
xychart-beta
    title "Hauswright/haus 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `78d8f857bb82` · [字段定义](../../DATASET.md)*

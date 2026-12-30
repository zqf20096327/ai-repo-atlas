# thom-heinrich/piratecontextprotocol

⭐ 1,932 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/thom-heinrich/piratecontextprotocol) · [官网](https://pcp.cx/) · 个人维护

**让用户用 HTTPS 链接向 AI agent 分享应用访问的开放协议**

PCP 是一个开放协议与参考服务器实现：应用所有者生成带权限范围的 HTTPS 链接，AI agent 通过 GET 请求打开链接读取数据或执行动作，服务器在每次调用时校验授权并返回带 NEXT/HELP 后续动作的结果，链接可随时撤销。提供 cockpit 仪表盘管理应用、创建链接、MCP 结果映射与设备文件分享，支持 Docker 与 Python 3.11+ 本地运行，含临时工作区快速体验。限制：GET 写操作与 HTTP safe-method 语义冲突，URL 默认限制 2,000 字节，泄露链接即泄露权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过普通 HTTPS GET 链接让 agent 访问应用，无需插件、SDK 或厂商审批
- 链接持有可撤销的权限范围，服务器在每次调用时校验授权
- cockpit 仪表盘管理应用与 agent 链接，支持 MCP 结果字段映射与本地文件分享
- 参考服务器实现 PCP 0.5 Basic、NBL 0.1 标准库与 PCP 0.4 兼容

## 适用场景

- 向网页型 agent 分享自有应用的数据读取与操作入口
- 在不暴露 API 凭证的情况下让 agent 调用工具
- 从本设备向 agent 临时分享文件（链接 10 分钟内过期）
- 通过 MCP 映射让 agent 反复读取指定的字段

## 场景标签

 · 领域:LLM 基础设施/agent 协议

## 证据(README 行号)

> L10: **Pirate Context Protocol (PCP)** is an open protocol that lets AI agents use applications through ordinary HTTPS l
> L92: **PCP** is for application owners who want to share access with a web-enabled agent. **Model Context Protocol (MCP)
> L45: Installation guide · Docker · Server source · Temporary workspace source

## 星数曲线

```mermaid
xychart-beta
    title "thom-heinrich/piratecontextprotocol 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 321 --> 2078
    line [467, 753, 887, 1050, 1161, 1932]
```

2026-12-24 467 → 2026-12-30 1,932（+1,465）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f1139693c089` · [字段定义](../../DATASET.md)*

# felhen-ai/mcp-proxmox

⭐ 20 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/felhen-ai/mcp-proxmox) · 组织维护

**让 AI 助手通过自然语言管理 Proxmox VE 集群的 MCP 服务器**

基于 MCP 协议的服务器，将 Proxmox VE 虚拟化集群的操作封装为工具供 AI 助手调用，覆盖节点/虚拟机/容器发现、启停、快照、存储浏览、备份恢复、创建/克隆、防火墙规则、迁移与模板 cloud-init 等约 30 个工具。通过环境变量配置 Proxmox 主机与 API token 连接；破坏性操作需二次 confirm=true 确认。以 pip/uvx 安装，提供 Claude Desktop、Claude Code、Cursor 的配置示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 30 个 MCP 工具覆盖虚拟机/容器全生命周期、存储、备份、防火墙与迁移
- 破坏性操作需二次 confirm=true，先返回影响警告再执行
- vm_screenshot 通过 VNC websocket 隧道实现，纯 stdlib 编写
- 提供 Claude Desktop / Claude Code / Cursor 接入配置

## 适用场景

- 用自然语言查看和管理家庭实验室的 Proxmox 集群
- 让 AI 助手批量创建、克隆虚拟机与容器测试环境
- 通过对话执行备份、快照与迁移等运维操作
- 在 AI 助手中查看虚拟机控制台截图并按键操作

## 场景标签

 · 领域:基础设施运维/虚拟化管理

## 证据(README 行号)

> L7: MCP server for managing Proxmox VE clusters through AI assistants like Claude, Cursor, and Cline.
> L9: Provision, manage, and monitor your entire Proxmox infrastructure through natural language. Create VMs and container

## 星数曲线

```mermaid
xychart-beta
    title "felhen-ai/mcp-proxmox 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-13", "2026-12-21"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-22 19 → 2026-12-21 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `27faae08d62c` · [字段定义](../../DATASET.md)*

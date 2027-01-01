# BarYamin/antigravity-mobile-addon

⭐ 10 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/BarYamin/antigravity-mobile-addon) · 个人维护

**在 Home Assistant 中以移动端聊天界面使用 Google Antigravity 智能体**

一个 Home Assistant 附加组件，为 Google Antigravity（agy CLI）提供移动优先的 Ingress Web 聊天界面，通过 Agent Client Protocol 经 JSON-RPC stdio 连接 `agy acp`。提供 Markdown 流式渲染、步骤卡片、会话管理、斜杠命令菜单、图片附件，并自动接入 Home Assistant 内置 MCP Server 以支持智能家居操作。默认交互审批模式，仅经 Ingress 访问、不暴露端口，编辑 YAML 前自动备份。需 Google 账号或 GEMINI_API_KEY，仅提供 amd64/aarch64 预构建镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 ACP 直连 `agy acp`，移动端 Ingress Web UI 流式呈现智能体步骤与操作
- 自动接入 Home Assistant MCP Server，预装 ha/yq/jq/yamllint/ripgrep 工具
- 默认交互审批模式、Ingress-only 无暴露端口、YAML 编辑前自动备份
- 提供 amd64/aarch64 预构建 GHCR 镜像与后台会话、消息队列等移动端功能

## 适用场景

- 在手机 HA Companion App 里与 Antigravity 智能体对话控制智能家居
- 让智能体编写和管理 Home Assistant 自动化与 Lovelace 面板
- 通过审批卡片控制智能体命令与文件编辑权限

## 场景标签

`聊天机器人` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A mobile-first native chat Web UI for Google Antigravity (<code>agy</code>) inside Home Assistant Ingress, powered 
> L13: **Antigravity Mobile** brings Google's autonomous AI coding and smart-home agent directly into the **Home Assistant

## 星数曲线

```mermaid
xychart-beta
    title "BarYamin/antigravity-mobile-addon 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-21", "2026-12-23", "2026-12-31", "2027-01-01"]
    y-axis "stars" 5 --> 11
    line [6, 7, 8, 9, 10, 10]
```

2026-12-14 6 → 2027-01-01 10（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `2bbacdf6f696` · [字段定义](../../DATASET.md)*

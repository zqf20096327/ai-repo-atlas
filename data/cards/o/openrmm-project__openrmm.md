# openrmm-project/openrmm

⭐ 24 · Go · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/openrmm-project/openrmm) · [官网](https://openrmm.io) · 组织维护

**给 MSP/IT 管理员的自托管 RMM，内置需人工审批的 AI 助手**

自托管的远程监控与管理（RMM）平台：自带 Go 交叉平台 Agent（Windows/Linux/macOS，单二进制自更新）、客户端/站点/设备层级、脚本库、监控告警、补丁管理与审计日志。AI 部分包括：接入任意 OpenAI 兼容端点（含本地模型）的 tool-calling 聊天助手，读取设备状态并提议操作，默认所有变更需人工批准；另提供 MCP 服务器供 Claude/ChatGPT 等外部 AI 以同样权限过滤和审批机制管理设备。远程访问可插拔：内置引擎、终端、MeshCentral、RustDesk。AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 聊天助手读取设备状态并提议操作，变更默认需人工批准，附 dry-run 预览与仅追加审计日志
- BYO 模型：任意 OpenAI 兼容端点（OpenAI、Ollama、vLLM 等），数据可留在自有基础设施
- 自有 Go Agent 单二进制跨平台自更新；可插拔远程访问（内置引擎/终端/MeshCentral/RustDesk）
- MCP 服务器连接外部 AI，工具按调用者权限与范围过滤，支持 OAuth 2.1 与可撤销令牌

## 适用场景

- 用自然语言让 AI 助手批量安装软件、生成离线设备报告，人工批准后执行
- 自托管替代将设备数据送往厂商云的 SaaS RMM
- 通过补丁管理盘点缺失系统更新并按策略审批与维护窗口执行
- 让 Claude/ChatGPT 通过 MCP 安全地管理内网设备群

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L15: An **open-source, self-hosted RMM** (Remote Monitoring & Management) with a
> L44: - **AI chat with tool-calling** — the model reads fleet state and proposes actions.
> L59: - **Classic RMM, too** — Client→Site→Agent hierarchy, RBAC users, script library

## 星数曲线

```mermaid
xychart-beta
    title "openrmm-project/openrmm 星数(近 12 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-27"]
    y-axis "stars" 12 --> 25
    line [13, 14, 15, 17, 16, 17, 18, 21, 22, 23, 24, 24]
```

2026-11-28 13 → 2026-12-27 24（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `542c7a99c181` · [字段定义](../../DATASET.md)*

# bruc3van/dsmatrix

⭐ 115 · JavaScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/bruc3van/dsmatrix) · [官网](https://dsmatrix.app) · 个人维护 · 中文 README

**面向企业的 DeepSeek 桌面客户端与私有化管理平台**

基于 DeepSeek Harness (dsh) 桌面底座构建的客户端加开源管理服务端：IT 通过控制台以飞书/钉钉/企微/OIDC 接入组织，将模型、MCP、Skill、插件与工具权限打包为场景包按全员/部门/个人下发；模型与 MCP 调用经服务端代理并纳入四级额度管控与链式审计，真实密钥保存在服务端。客户端内置离线签名 Python 运行时，支持内网托管更新。同一安装包无企业配置时作为个人桌面端使用。服务端以 Docker Compose + PostgreSQL 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 场景包按岗位下发模型/MCP/Skill/插件策略，工具权限分 standard/office/strict 三级
- 模型与 MCP 统一额度管控，超限降级，用量 CSV 导出对账
- 真实上游密钥加密存于服务端，端侧仅持单设备访问密钥
- 安装包离线内置签名 Python 3.12.16 与办公库，支持内网托管更新与强制升级

## 适用场景

- 企业统一向员工分发受控的 AI 桌面工作台
- 按部门或岗位管控 Agent 工具权限并留存审计日志
- 财务按成员/部门/模型汇总调用与费用对账
- 内网私有化部署并托管客户端安装包与运行时

## 场景标签

`模型网关` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5: **基于 DeepSeek Harness (`dsh`) 的开源企业级桌面客户端与私有化管理平台。支持飞书/钉钉/企微/OIDC 接入、模型与 MCP 服务端代理、统一额度、场景包分发（插件/Skill/工具权限）、离线 Pyth
> L28: 客户端基于上游 `deepseek-harness` 官方桌面底座（`dsh-v0.3.0-rc.3`）构建，采用 `3×3` 圆角点阵鲸鱼 Logo 与独立数据目录 `~/.dsmatrix`，安装包内已包含固定版本的官方 `@
> L97: - **统一模型库与流式网关加固（协议 v5）**：在控制台「模型库」中集中对接任意 OpenAI 兼容上游或 LiteLLM，配置目录可见性、单价以及与 `@deepseek-ai/dsh-llm-pi-ai` 严格对齐的**上

## 星数曲线

```mermaid
xychart-beta
    title "bruc3van/dsmatrix 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 113 --> 116
    line [114, 115, 115]
```

2026-12-19 114 → 2026-12-21 115（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `1adf16ca2136` · [字段定义](../../DATASET.md)*

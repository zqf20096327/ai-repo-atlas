# bruc3van/dsmatrix

⭐ 117 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/bruc3van/dsmatrix) · [官网](https://dsmatrix.app) · 个人维护 · 中文 README

**给企业的 DeepSeek Harness 私有化桌面客户端与管理平台**

由桌面客户端与管理服务端两个组件构成：客户端基于上游 deepseek-harness 官方桌面底座，内置固定版本官方 @deepseek-ai/dsh 运行时；服务端提供飞书/钉钉/企微/OIDC 身份接入、模型与远程 MCP 代理网关、四级周期额度、场景包（Skill/插件/工具权限）下发、离线 Python 运行时、内网更新托管与链式审计日志。企业模式无配置时同一安装包可作为个人桌面端使用。离线 Python 仅覆盖 Windows x64 与 macOS arm64，生产部署仅支持 PostgreSQL。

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

- 服务端模型与远程 Streamable HTTP MCP 代理，真实上游密钥留存服务端、终端仅持单设备密钥
- 场景包按全员/部门/个人叠加下发工具策略（standard/office/strict 三级）
- 离线打包 74 个 MIT/Apache-2.0 开源 Skill 与签名 Python 3.12.16 办公库
- 四级周期额度（超限可降级备选模型）与 UTF-8 CSV 对账导出

## 适用场景

- 需要数据不出内网的组织私有化部署 AI 办公客户端
- 向非技术员工统一分发并管控岗位级 Agent 工具权限
- 按部门统一管理模型调用预算与用量对账
- 个人在无企业配置时直接作桌面客户端使用

## 场景标签

`AI 助手` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: 面向组织提供统一身份认证、模型与远程 MCP 服务端代理、周期额度管控、场景包分发（Skill / 插件 / 工具策略）、离线 Python 运行时、内网更新托管与防篡改链式审计；在无企业配置的设备上，同一安装包可直接作为个人桌面端
> L28: - **管理服务端与 Web 控制台（发布标签 `console-v*`）**：私有化管理后端（`apps/server`）与单页管理控制台（`apps/console`），负责身份同步、策略编排、代理网关、计量计费、包托管与审计

## 星数曲线

```mermaid
xychart-beta
    title "bruc3van/dsmatrix 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-23"]
    y-axis "stars" 113 --> 118
    line [114, 115, 117]
```

2026-12-19 114 → 2026-12-23 117（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `4e8441c64545` · [字段定义](../../DATASET.md)*

# bruc3van/dsmatrix

⭐ 124 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/bruc3van/dsmatrix) · [官网](https://dsmatrix.app) · 个人维护 · 中文 README

**基于 DeepSeek Harness 的企业私有化 LLM 桌面客户端与管理平台**

由桌面客户端与管理服务端两组件构成：客户端基于 deepseek-harness 官方桌面底座并内置 dsh 运行时，服务端提供身份认证（飞书/钉钉/企业微信/OIDC）、模型与 MCP 代理网关、四级周期额度、企业知识库、场景包（Skill/插件/工具策略）下发、离线 Python 运行时、内网更新托管与链式审计。支持纯内网部署，无企业配置时同一安装包可直接作为个人桌面端使用；提供 Windows/macOS/Linux 安装包与服务端 Docker Compose 部署方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型与远程 MCP 代理网关，真实上游密钥留存服务端，终端仅持单设备密钥
- 场景包按全员/部门/个人叠加下发，含三级工具策略（standard/office/strict）
- 内网镜像打包 74 个 MIT/Apache-2.0 开源 Skill 与离线签名 Python 3.12.16 运行时
- 三员分立治理、设备并发限制与防篡改链式审计日志

## 适用场景

- 组织需要数据不出内网的私有化 Agent 部署
- 向非技术岗位统一下发受权限管控的 Agent 工作台
- 按部门/岗位控制模型与 MCP 调用额度并对账
- 内网环境托管客户端安装包与运行时更新

## 场景标签

`模型网关` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5: **基于 DeepSeek Harness（`dsh`）的开源企业级桌面客户端与私有化管理平台。**
> L36: - **管理服务端与 Web 控制台（发布标签 `console-v*`）**：私有化管理后端（`apps/server`）与单页管理控制台（`apps/console`），负责身份同步、策略编排、代理网关、计量计费、包托管与审计
> L82: - **模型代理网关**：集中对接任意 OpenAI 兼容上游或 LiteLLM，维护上下文窗口、最大输出 Token、输入模态（文本 / 图片）、推理等级与计价目录；未登记模型直接拒绝调用，停用仍在场景包或回退策略中引用的模型时

## 星数曲线

```mermaid
xychart-beta
    title "bruc3van/dsmatrix 星数(近 6 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 113 --> 125
    line [114, 115, 117, 120, 123, 124]
```

2026-12-19 114 → 2026-12-26 124（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `d3287d6298d5` · [字段定义](../../DATASET.md)*

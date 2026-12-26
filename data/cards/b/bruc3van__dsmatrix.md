# bruc3van/dsmatrix

⭐ 124 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/bruc3van/dsmatrix) · [官网](https://dsmatrix.app) · 个人维护 · 中文 README

**企业私有化部署的 DeepSeek Harness 桌面客户端与管理平台**

由桌面客户端与管理服务端两个组件构成：客户端基于上游 deepseek-harness 底座，内置 @deepseek-ai/dsh 运行时与离线 Python；服务端提供飞书/钉钉/企微/OIDC 认证接入、模型与远程 MCP 代理网关、四级周期额度、企业知识库、场景包分发（Skill/插件/工具权限）与防篡改链式审计。面向需要数据不出内网的科研院所、机关与国企业单位；无企业配置时同一安装包可作个人桌面端使用。支持 Docker Compose 部署与内网托管更新。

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

- 模型代理网关与远程 Streamable HTTP MCP 代理，上游密钥留存服务端
- 场景包按全员/部门/个人下发，三级岗位工具策略（standard/office/strict）
- 离线打包 74 个 MIT/Apache-2.0 Skill 与签名 Python 3.12.16 运行时
- 三员分立治理、单设备密钥与防篡改链式审计日志

## 适用场景

- 组织内网私有化部署 AI 助手，业务数据与审计日志留存自有服务器
- 向非技术岗位统一分发客户端并按岗位管控工具权限
- 通过服务端统一采购上游模型、按额度与 CSV 对账控制成本

## 场景标签

`模型网关` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L35: - **桌面客户端（发布标签 `v*`）**：基于上游 `deepseek-harness` 官方桌面底座构建，内置固定版本官方 `@deepseek-ai/dsh` 运行时，无需终端单独安装 Node.js 或 `dsh` CL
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `1225ba140f37` · [字段定义](../../DATASET.md)*

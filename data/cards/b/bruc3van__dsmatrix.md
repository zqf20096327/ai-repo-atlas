# bruc3van/dsmatrix

⭐ 123 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/bruc3van/dsmatrix) · [官网](https://dsmatrix.app) · 个人维护 · 中文 README

**给企业的 DeepSeek Harness 桌面客户端与私有化管理平台**

由桌面客户端与管理服务端两部分组成：客户端基于官方 @deepseek-ai/dsh 运行时内置打包，无需单独安装 Node.js；服务端提供身份认证（飞书/钉钉/企微/OIDC）、模型与远程 MCP 代理、四级周期额度、企业知识库、场景包下发（Skill/插件/三级工具权限策略）、离线 Python 运行时托管、内网更新门户与链式审计日志。无企业配置时同一安装包可直接作为个人桌面端使用。采用 Docker Compose 部署服务端，客户端提供 macOS/Windows/Linux 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 服务端模型/MCP 代理网关，真实上游密钥留存服务端，终端仅持单设备密钥
- 三级岗位工具策略（standard/office/strict）与场景包按全员/部门/个人叠加下发
- Windows/macOS 离线内置签名 Python 3.12.16 及办公数据处理库
- 防篡改链式审计日志与可选三员分立治理

## 适用场景

- 在内网私有化部署 DeepSeek Harness 并将提示词、审计日志留存在自有服务器
- 向非技术岗位统一下发带工具权限管控的 Agent 桌面端
- 通过统一额度与 CSV 对账控制单位 AI 使用预算
- 集中托管企业知识库与内部插件、Skill 分发

## 场景标签

`模型网关` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5: **基于 DeepSeek Harness（`dsh`）的开源企业级桌面客户端与私有化管理平台。**
> L28: - **管理服务端与 Web 控制台（发布标签 `console-v*`）**：私有化管理后端（`apps/server`）与单页管理控制台（`apps/console`），负责身份同步、策略编排、代理网关、计量计费、包托管与审计
> L74: - **模型代理网关**：集中对接任意 OpenAI 兼容上游或 LiteLLM，维护上下文窗口、最大输出 Token、输入模态（文本 / 图片）、推理等级与计价目录；未登记模型直接拒绝调用，停用仍在场景包或回退策略中引用的模型时

## 星数曲线

```mermaid
xychart-beta
    title "bruc3van/dsmatrix 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 113 --> 121
    line [114, 115, 117, 120]
```

2026-12-19 114 → 2026-12-24 120（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `c3be640fa75e` · [字段定义](../../DATASET.md)*

# nexus-research-lab/nexus

⭐ 170 · Go · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/nexus-research-lab/nexus) · [官网](https://www.nexusos.cn) · 组织维护 · 中文 README

**面向个人与研究团队的多 Agent 协作工作台平台**

Nexus 是开源 Agent 工作空间，将个人助理、目录级项目绑定、多 Agent Room 协作整合于一体。主会话即时响应并把编码、研究、文件生成委派给并行后台线程；每个 Agent 拥有独立工作区与文件记忆，配合定时任务、Goal 与 WorkGraph 跟进。默认运行时 `nxs` 为闭源可执行文件（不属本仓库），`claude` 后端依赖另装的 Claude Code；提供 macOS/Windows 桌面安装包与 Docker Compose 服务器部署，Control 默认用 SQLite、可切换 PostgreSQL。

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

- 多 Agent Room 协作：独立身份、工作区、文件记忆、@mentions 与 WorkGraph
- 主窗口前台加并行后台线程，Outputs 面板即时预览交付文件
- 双运行时后端：`nxs`（默认闭源）与 Claude Code（`claude`）可替换
- 集成 Chrome 扩展、Computer Use、办公 Skills 与飞书/钉钉/腾讯文档等 Connectors

## 适用场景

- 在 Room 里组织多个具名 Agent 分工、交接并审查长任务
- 把本地代码库目录绑定为项目，配独立记忆与定时任务长期推进
- 部署为团队共享的 Web 服务并管理成员与订阅

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L13: Nexus is an open-source Agent workspace for individuals, research teams, and developers—bringing a personal assista
> L45: Nexus supports two Agent runtime backends: `nxs` and `claude`. Official Nexus
> L48: replaceable subprocess behind the open-source Agent SDK Bridge contract.

## 星数曲线

```mermaid
xychart-beta
    title "nexus-research-lab/nexus 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-15", "2026-12-20", "2026-12-21"]
    y-axis "stars" 163 --> 171
    line [164, 165, 166, 167, 168, 169, 170, 170]
```

2026-11-22 164 → 2026-12-21 170（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `8f37e6a7e3ee` · [字段定义](../../DATASET.md)*

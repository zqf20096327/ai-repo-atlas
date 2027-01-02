# wzsgdb-gth/NX-Agent-Kit

⭐ 13 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/wzsgdb-gth/NX-Agent-Kit) · 个人维护 · 中文 README

**让 AI Agent 通过 MCP 接入 Siemens NX 进行机械建模的框架**

面向使用 Siemens NX（UG）的机械设计用户：通过本地 Python 运行 nx_api 与 nx_runtime 两个 MCP 服务，把 NXOpen 二次开发接口提供给支持 MCP 的 Agent（如 Claude Code、Cursor），用自然语言创建零件、检查几何、导出 STEP，并以重开 PRT 核验尺寸。收录 126 项工具声明、55 份技能正文与 165 条资料题录，默认不加载。当前处于开发预览阶段，仅在 NX 1872 实测后台长方体建模；需 Windows x64 与已获许可的 NX，不提供模型推理或 NX 许可证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- nx_api 检索本机 NXOpen 文档，nx_runtime 调度 126 项工具声明
- 后台 Journal 建模 + PRT 重开核验实体数与包围盒
- Skills 与本地知识库按任务检索（制图、公差、工艺）
- 统一管理器按需调用 5 个第三方 MCP 服务，默认不安装

## 适用场景

- 用自然语言让 Agent 在现有 NX 1872 中创建并核验零件
- 让 Agent 检查当前工作部件的实体、尺寸与体积
- 按本机 NXOpen 接口编写并验证独立适配器扩展工具

## 场景标签

 · 领域:工业软件/CAD 自动化

## 证据(README 行号)

> L26: 旧版 UG 已经提供了 NXOpen 二次开发接口。NX-Agent-Kit 用 Python 和本地 MCP 服务把这些接口接给 Agent。以 NX 1872 为例，你可以保留现有版本，先试一个能用尺寸验收的小任务。
> L130: **核心框架怎样连接 UG？** 外部 Python 运行两个 MCP 服务。`nx_api` 检索本机 NXOpen 文档，`nx_runtime` 调度可用工具。后台 Journal 通过 `run_journal.exe`
> L46: > 运行环境为 Windows x64、已安装并获得许可的 Siemens NX，以及能执行本机命令并支持 MCP 的 Agent，例如 WorkBuddy、Codex、Claude Code 或 Cursor。

## 星数曲线

```mermaid
xychart-beta
    title "wzsgdb-gth/NX-Agent-Kit 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 14
    line [3, 12, 13, 13]
```

2026-12-30 3 → 2027-01-02 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `34280ac07f8c` · [字段定义](../../DATASET.md)*

# DeconBear/hadamard

⭐ 15 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/DeconBear/hadamard) · [官网](https://deconbear.github.io/hadamard/) · 个人维护 · 中文 README

**面向工程与研究者的本地优先 AI 原生可视化画布与 agent 运行时**

Hadamard 仓库包含两个主要工具：Hadamard Canvas 是一个本地优先的可视化画布，人可通过直接操作编辑页面，agent 通过 JSON-first 的 CLI/HTTP 协议（稳定 ID、patch、revision、执行提案）读写同一份文档；功能覆盖 Git 侧栏、多种页面类型、导出（HTML/PDF/PPTX/DOCX）与中英文 UI。Hadamard Harness 提供 agent 运行时，含独立单 agent 产品（Read/Glob/Grep/Edit/Write/Bash 六工具、审批、任务恢复）与完整 TypeScript SDK。Windows/macOS/Linux 提供桌面安装包，另有 npm CLI 与源码构建路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 人与 agent 共享同一份本地文档模型，无需导出第二格式
- JSON-first CLI/HTTP 协议：read/apply/propose/compose/lint，带 revision 与提案审核
- Agent Skill 写入 .agents/skills 约定路径，供后续 agent 会话发现
- 导出 HTML/PDF/PNG/PPTX/DOCX，全屏演示与演讲者备注

## 适用场景

- 让 agent 通过 CLI 直接读写与修补画布上的工程/研究文档
- 本地管理含 Markdown、HTML、LaTeX 公式与图形的长文档与幻灯片
- 在画布内完成 Git 分支、提交与语义化 diff 审查
- 在无显示器服务器上通过 hcanvas serve 加 SSH 隧道远程访问工作区

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Hadamard Canvas (Hcanvas)** is a local-first, AI-native canvas for engineering and research work. It is the stand
> L21: Most visual tools end up either human-only or agent-only. Hcanvas keeps a single local document model:
> L79: ### Agent-native by design

## 星数曲线

```mermaid
xychart-beta
    title "DeconBear/hadamard 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-19", "2026-12-31"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-02 14 → 2026-12-31 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `e394bc3d11b6` · [字段定义](../../DATASET.md)*

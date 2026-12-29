# shan-eda/eda-flow-agent

⭐ 14 · Python · 推送 2026-12-13 · [GitHub](https://github.com/shan-eda/eda-flow-agent) · 个人维护 · 中文 README

**让 AI 客户端直连嘉立创EDA CLI 完成画板全流程的 Skill**

以 SKILL.md 形式交付的嘉立创 EDA 专业版设计工作流：通过纯 Python 标准库脚本 eda_bridge.py 调用桌面客户端 V4.1.60+ 内置的 lceda-pro.exe 原生 CLI，无需插件、MCP 或 Node.js。内置默认开启的只读子 Agent 盲审机制（2 必跑 + 2 按需），并以 DESIGN.md、BOM.csv、CHECKLIST.md 三份活文档驱动需求确认、真实查件与检查核销。需配合 Codex/Claude Code 等支持 SKILL.md 的 AI 客户端使用，依赖本地桌面客户端，网页版不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零插件/零 MCP/零 Node.js，直接调用官方内置原生 CLI
- 默认开启只读子 Agent 独立盲审（2 必跑 + 2 按需），不支持时自动降级自检
- 三份工作目录活文档（DESIGN.md/BOM.csv/CHECKLIST.md）驱动工程闭环
- 提供 AI Agent 自动安装协议与 .skill 离线包两种安装方式

## 适用场景

- 用 AI 从零设计一块板子并生成方案、BOM 与 PCB
- 在已有嘉立创 EDA 工程上让 AI 只读检查后修改或整理
- 布线铺铜完成后让独立子 Agent 复查 DRC 与网表一致性

## 场景标签

 · 领域:电子设计自动化/硬件开发工具

## 证据(README 行号)

> L5: > **一句话让你的 AI 配好全流程画板 Skill**：直连 **嘉立创 EDA 专业版桌面客户端（V4.1.60+）官方内置原生 CLI（`lceda-pro.exe`）**，**零第三方扩展、零 MCP、零 Node.js 
> L6: > 适配 **Codex / Claude Code / Antigravity / Cursor** 等支持 `SKILL.md` 的 AI 客户端。
> L28: 2. **三份工作目录活文档驱动**：开画前在项目根部沉淀并全程维护 `DESIGN.md`（顶层白话确认摘要 + 工程详细设计与 PCB 前置策略）、`BOM.csv`（真实查件与参考报价，严禁编造料号或假价格）、`CHECKL

## 星数曲线

```mermaid
xychart-beta
    title "shan-eda/eda-flow-agent 星数(近 9 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 15
    line [3, 5, 7, 9, 10, 11, 12, 14, 14]
```

2026-12-13 3 → 2026-12-29 14（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `4ef5d525a449` · [字段定义](../../DATASET.md)*

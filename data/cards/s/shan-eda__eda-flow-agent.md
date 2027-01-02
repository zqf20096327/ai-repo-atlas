# shan-eda/eda-flow-agent

⭐ 16 · Python · 推送 2026-12-13 · [GitHub](https://github.com/shan-eda/eda-flow-agent) · 个人维护 · 中文 README

**让 AI 通过嘉立创 EDA 原生 CLI 全流程画板的 Skill**

一个以 SKILL.md 交付的 Agent 技能包：通过封装脚本直接调用嘉立创 EDA 专业版桌面客户端内置的 lceda-pro.exe 原生 CLI，无需第三方插件、MCP 或 Node.js 桥接。工作流覆盖需求引导、真实查件 BOM、检查清单维护、原理图绘制、PCB 手工布局布线、铺铜与 DRC 核销，并内置只读子 Agent 盲审机制（2 必跑 + 2 按硬阈值触发）与 DESIGN.md/BOM.csv/CHECKLIST.md 三份活文档闭环。面向使用 Codex/Claude Code 等 AI 客户端的硬件设计者，需自备嘉立创 EDA 客户端 V4.1.60+ 与 Python 3.8+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零插件/零 MCP/零 Node.js，直接调用官方原生 CLI lceda-pro.exe
- 只读子 Agent 独立盲审：导入 PCB 前与导出交付前各必跑一次
- 三份活文档（DESIGN.md/BOM.csv/CHECKLIST.md）驱动工程变更闭环
- 封装脚本仅依赖 Python 标准库，提供 Skill 完整性校验与离线 .skill 打包

## 适用场景

- 用自然语言让 AI 从零设计一块板子并出方案和 BOM
- 让 AI 只读检查并修改我当前打开的嘉立创 EDA 工程
- 国内网络环境下通过 Gitee 镜像一键配置画板 Skill

## 场景标签

 · 领域:电子设计自动化/硬件开发工具

## 证据(README 行号)

> L5: > **一句话让你的 AI 配好全流程画板 Skill**：直连 **嘉立创 EDA 专业版桌面客户端（V4.1.60+）官方内置原生 CLI（`lceda-pro.exe`）**，**零第三方扩展、零 MCP、零 Node.js 
> L6: > 适配 **Codex / Claude Code / Antigravity / Cursor** 等支持 `SKILL.md` 的 AI 客户端。
> L38: 3. **官方原生 CLI 直连 + 现场查文档**：封装脚本 `scripts/eda_bridge.py` 直接调用 `lceda-pro.exe` 与内置 `doc api`，严禁盲猜接口或层枚举；写入前强制校验当前会话、工

## 星数曲线

```mermaid
xychart-beta
    title "shan-eda/eda-flow-agent 星数(近 11 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 17
    line [3, 5, 7, 9, 10, 11, 12, 14, 15, 16, 16]
```

2026-12-13 3 → 2027-01-02 16（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `e9aa28aa2d62` · [字段定义](../../DATASET.md)*

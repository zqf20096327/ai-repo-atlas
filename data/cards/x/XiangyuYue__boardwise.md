# XiangyuYue/boardwise

⭐ 19 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/XiangyuYue/boardwise) · 个人维护 · 中文 README

**给编码 Agent 用的嘉立创EDA原理图/PCB离线审查工具**

面向 EasyEDA Pro（立创EDA专业版）与 KiCad 文件的本地 AI 助手工具层：以 CLI/技能文件/DSH 工具形式供 Claude Code、Codex、Kimi Code、DeepSeek Harness 等编码 Agent 调用。核心包括 24 条设计规则的离线审查（LDO 裕量、USB CC、电源路径追踪等）、三值 completion verdict 与证据输出、受控绘图（编译器+格式校验+网表回读+渲染复核三道门）、以及 preview→authorize→readback 的本地受控编辑。全部在本机运行，无云服务；Windows 为主环境，支持 Python 源码安装或 Releases 单文件 exe。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 条设计规则的离线原理图/PCB 审查，支持 .epro2/.eprj3/KiCad 文件
- 审查到画布的 review-to-edit：预览→授权→回读的受控写入流程
- install-skill 可为 Claude Code/Kimi Code/DeepSeek Harness 安装审查 SOP
- 一条 export-fab 命令输出 Gerber、坐标与 BOM 制造包

## 适用场景

- 让编码 Agent 代理执行原理图审查并给出证据化结论
- 离线解析检查 LDO 裕量、电源路径、NC 网络等电路语义问题
- 从函数描述生成多页原理图工程并经三道门验证
- 审查后把发现标注回打开的编辑器页面

## 场景标签

 · 领域:硬件设计/EDA

## 证据(README 行号)

> L5: A local AI-assistant harness for schematic and board judgment, controlled drawing
> L154: AI coding agent (Claude Code / Codex / Kimi Code / DeepSeek Harness)
> L175: - **Give your AI the review SOP.** `boardwise install-skill` installs the skill for

## 星数曲线

```mermaid
xychart-beta
    title "XiangyuYue/boardwise 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-29"]
    y-axis "stars" 13 --> 20
    line [14, 15, 16, 17, 18, 19, 19]
```

2026-11-30 14 → 2026-12-29 19（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `d5d7999780ca` · [字段定义](../../DATASET.md)*

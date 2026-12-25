# XiangyuYue/boardwise

⭐ 19 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/XiangyuYue/boardwise) · 个人维护 · 中文 README

**面向 EasyEDA Pro/KiCad 的本地 AI 助手框架，做原理图与 PCB 审查**

为 EasyEDA Pro 与 KiCad 文件提供本地 AI 助手框架：离线解析 .epro2/.eprj3/.kicad_sch/.kicad_pcb 文件，运行 24 条设计规则的电路语义审查（LDO 裕量、分压容差、电源路径追踪等），三值裁决并输出证据报告；支持受控原理图绘制（三重验证门）与带授权回读的守护式本地编辑。所有处理在本机环回运行，无需云服务。审查结果可通过 review-mark 画回打开的页面。面向使用 Claude Code/Codex 等 coding agent 的硬件工程师。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 条设计规则的原理图与 PCB 语义审查，三值裁决（complete/complete-with-open-items/incomplete）
- 每次写入走 preview → authorize → readback 流程
- 受控原理图绘制，交付需通过格式校验、网表回读、原生渲染视觉审查三重门
- 一条 export-fab 命令写出 Gerber、贴片坐标与 BOM

## 适用场景

- 画完原理图后让 AI 助手做离线设计审查并给出证据报告
- 审查发现的问题授权后直接画回画布并复检
- 无编辑器环境下命令行审查 KiCad 单页文件
- 一键导出制板全套生产文件

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: A local AI-assistant harness for schematic and board judgment, controlled drawing
> L62: **1. Schematic and PCB review (the judgment layer).** One `boardwise checkup`
> L151: Everything runs on your own machine over loopback — no cloud service is required.

## 星数曲线

```mermaid
xychart-beta
    title "XiangyuYue/boardwise 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-02", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-25"]
    y-axis "stars" 12 --> 20
    line [13, 14, 15, 16, 17, 18, 19, 19]
```

2026-11-26 13 → 2026-12-25 19（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `bb86baafff0a` · [字段定义](../../DATASET.md)*

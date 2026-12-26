# MockingbirdSqueeze/LLM-VRAM-Quant-Calculator

⭐ 13 · MIT · 推送 2026-12-13 · [GitHub](https://github.com/MockingbirdSqueeze/LLM-VRAM-Quant-Calculator) · 个人维护

**Windows 本地 LLM 显存与上下文长度计算工具**

面向 Windows 10/11 的本地 LLM 部署辅助工具，按 7B–70B 模型规模、Q4/Q6/Q8 量化等级与 KV-cache 上下文长度计算 VRAM 需求。以单文件夹便携形式分发，解压后直接运行 exe，完全离线运行、无账户登录；修改系统设置前自动生成备份快照，支持一键回滚。README 中工作流与系统设置修改（注册表备份 .reg）的描述与计算器定位存在混述，实际功能范围以程序为准。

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

- 按模型规模（7B–70B）、量化等级（Q4/Q6/Q8）与 KV-cache 上下文计算 VRAM 需求
- 便携单文件夹部署，解压即运行，无需安装器
- 完全本地离线运行，无云账户与遥测
- 修改前自动备份快照，支持一键撤销

## 适用场景

- 本地部署 LLM 前估算显卡显存是否够用
- 比较不同量化等级与上下文长度下的显存占用
- Windows 上便携运行、不污染系统的工具场景

## 场景标签

 · 领域:本地 LLM 部署辅助工具

## 证据(README 行号)

> L10:  Calculate exact VRAM requirements for 7B–70B models across Q4/Q6/Q8 quantizations and KV-cache context sizes. Ligh
> L25: Calculate exact VRAM requirements for 7B–70B models across Q4/Q6/Q8 quantizations and KV-cache context sizes. Desig
> L8:  🤖 Local LLM VRAM & Context-Length Calculator for Windows (2026)

## 星数曲线

```mermaid
xychart-beta
    title "MockingbirdSqueeze/LLM-VRAM-Quant-Calculator 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 12 --> 21
    line [20, 19, 13, 13]
```

2026-12-14 20 → 2026-12-26 13（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `045d42b40f5a` · [字段定义](../../DATASET.md)*

# XiangyuYue/boardwise

⭐ 19 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/XiangyuYue/boardwise) · 个人维护 · 中文 README

**让 AI 助手离线审查 EasyEDA Pro 原理图/PCB 并安全落地修改**

boardwise 是面向 EasyEDA Pro（及部分 KiCad）的 AI 助手 harness：把元件、引脚、网络等设计文件内容提供给 Claude Code、Codex、Kimi Code 等编码代理，供其执行离线原理图审查（23 条设计规则、数据手册缺口检查）、电源路径追踪、审查后本地修改（预览→授权→回读→复审），并支持一键导出 Gerber/贴片/BOM 和从电路意图编译图纸。三层架构全部本地运行、不经云端；作者明示部分能力尚处开发阶段，未覆盖 DRC 清理与生产签核。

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

- 23 条设计规则审查与数据手册缺口报告，离线运行示例无需编辑器
- 审查到本地修改流程：预览→授权→回读→复审确认问题消除
- 电路意图编译为可读图纸（分压/RC/LDO 等），拒绝错误连线
- 标注评估集签名切分为调优/验收两堆，验收堆不泄漏进评分

## 适用场景

- 用 Claude Code 等代理对 EasyEDA Pro 项目做离线原理图审查
- 追踪保险丝到负载的供电路径并估算压降与损耗
- 让 AI 提出修改预览、人工批准后写回编辑器并复审
- 一键导出 Gerber、贴片与 BOM 制造包

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: Boardwise gives coding agents such as Claude Code, Codex and Kimi Code access
> L175: Three layers, all on your own machine — nothing goes through a cloud:
> L178: AI assistant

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b279a4cd1d94` · [字段定义](../../DATASET.md)*

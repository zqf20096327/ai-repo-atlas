# sodam-ai/SoDam-Agent-Desktop-Skills

⭐ 4 · PowerShell · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/sodam-ai/SoDam-Agent-Desktop-Skills) · 组织维护

**让 Claude Code/Codex 安全操作 Windows 应用的 AI 技能文档包**

以文档形式（非程序）提供的 AI 技能：为 Claude Code、Codex 等 AI 工具通过 agent-desktop 操控 Windows 应用时提供安全规则（读/输入/发送删除/系统设置四级权限）、本机实测陷阱（set-value 输入、2000 字限制、PERM_DENIED 处理）与实测数据表。附练习用测试窗口脚本、28 项自检脚本与用户测试指南。仅在作者一台 Windows 11 机器上验证，不含 agent-desktop 命令语法本身。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四级安全规则：直接可做/一次确认/明确许可/不做
- 隐私保护：未指名的私人窗口不读取，窗口清单不落盘
- 本机实测陷阱与 App 实测表（5 个文件，含测试窗口脚本）
- 提供 selfcheck.py 28 项自检与分步用户测试指南

## 适用场景

- 让 Claude Code/Codex 操作 Windows 应用前加载安全规则
- 避免 AI 误读聊天/文档窗口或执行不可撤销操作
- 在专用测试窗口中练习桌面自动化操作

## 场景标签

`GUI 自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L5: > **한 줄 요약:** AI 도구(Claude Code, Codex 등)가 윈도우 프로그램을 대신 조작할 때, **실수로 개인 정보를 보여 주거나 되돌릴 수 없는 일을 하지 않도록** 지켜야 할 규칙을 담은
> L45: `sodam-desktop`은 이 문제를 막기 위해 **안전 규칙, 이 PC에서 실제로 확인한 함정, 측정한 사실**을 5개 파일로 정리한 **스킬**(AI가 읽는 안내서 묶음)입니다. agent-deskt
> L315: |**`sodam-desktop` 스킬**|안전 규칙, 이 PC 함정, 실측표|**이 프로젝트**|

## 星数曲线

```mermaid
xychart-beta
    title "sodam-ai/SoDam-Agent-Desktop-Skills 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-09 4 → 2026-12-10 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `6b75506f0c00` · [字段定义](../../DATASET.md)*

# AtlasOmnia/EMH-A-Hermes-Diagnostic-Profile

⭐ 61 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/AtlasOmnia/EMH-A-Hermes-Diagnostic-Profile) · [官网](https://hermesagenttools.com/) · 组织维护

**Hermes Agent 诊断配置档：检查、答疑、监控与救援**

面向 Hermes Agent 用户的非官方诊断 profile：提供只读检查脚本（逐 profile 检查并扫描日志中的脱敏问题模式）、常见问题问答、无模型调用的免费夜间监控、每周社区帮助线程收集与人工审核的知识沉淀，以及可选的救援 USB 基线比对流程。任何修复动作均需用户显式批准，默认不自动更新、重启或修改配置。通过 git clone 后经 hermes profile install 安装，支持 macOS/Windows/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只读优先的检查脚本，输出 plain/verbose/JSON 三种格式
- 无模型调用的免费夜间监控，仅在出现新增/恶化/已解决发现时输出
- 证据分级标注（Observed/Reproduced/Confirmed 等）与显式批准的修复流程
- 六个分类技能：triage/runtime/gateway/extensions/rescue/release

## 适用场景

- 诊断 Hermes Agent 安装、内存、provider、插件与 MCP 问题
- 定时比对夜间检查快照，及早发现新增故障
- 需要在不自动改动配置的前提下安全排查故障

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **A read-only-first diagnostic profile that checks, answers, watches, learns, and helps rescue Hermes Agent.**
> L17: - **Checks** — From the repository root, run `python skills/emh-triage/scripts/emh_check.py --all-profiles` to chec

## 星数曲线

```mermaid
xychart-beta
    title "AtlasOmnia/EMH-A-Hermes-Diagnostic-Profile 星数(近 9 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-15", "2026-11-16", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-08"]
    y-axis "stars" 48 --> 62
    line [49, 51, 52, 53, 52, 57, 60, 61, 61]
```

2026-11-08 49 → 2026-12-08 61（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c01b3c8fb7a2` · [字段定义](../../DATASET.md)*

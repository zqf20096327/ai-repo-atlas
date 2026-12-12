# ZenoWangzy/zenoforge

⭐ 5 · Shell · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/ZenoWangzy/zenoforge) · 个人维护 · 中文 README

**自托管编码代理流水线：把 GitHub issue 自动推进到合并**

Zenoforge 以 npm 包形式安装，将用户已有的编码代理 CLI（codex、claude、zcode）编排成固定阶段链：triage、recut、implement、review、repair、merge，用 GitHub 标签承载状态，含双循环调度、有界合并队列、main 变红时自动定位并回退 culprit 提交、按 CPU/内存做容量准入、健康评分与成本核算。要求 Node 20+、git、已认证 gh、jq、python3、bash 4+。当前为 alpha，代理以用户权限非沙箱运行，release/acceptance/advisor 阶段未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- issue 到 merge 的固定阶段链，GitHub 标签承载状态
- 单 worker 接口接入 Codex 与 ZCode，支持熔断与故障转移
- review 环节使用与实现者不同的模型 provider（默认 Claude）
- 容量准入检查 CPU/内存，merge 队列按不相交路径并发

## 适用场景

- 让编码代理无人值守地处理仓库 issue 直至合并
- 对 agent 生成的 PR 做跨 provider 审查与自动合并
- main 分支变红时自动定位并回退问题提交

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: Zenoforge is a self-hosted software factory. The coding-agent CLIs you already have (`codex`, `claude`, `zcode`) ta
> L62: Two loops share GitHub labels and per-issue state. The issue loop (`engine/run-tick.sh`, every 5 minutes) decides s

## 星数曲线

```mermaid
xychart-beta
    title "ZenoWangzy/zenoforge 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-12"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-06 4 → 2026-12-12 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `eba8e2a2ca64` · [字段定义](../../DATASET.md)*

# mcpware/IntentProbe

⭐ 10 · Python · Apache-2.0 · 推送 2026-11-21 · [GitHub](https://github.com/mcpware/IntentProbe) · [官网](https://mcpware.github.io/IntentProbe/) · 个人维护

**为 AI agent 提供基于激活探针的安全检测与分类工具**

IntentProbe 在 CPU 上运行一次冻结的小型语言模型（0.5B/1B），通过共享 hidden-state 总线将激活值分发给多个独立训练的线性探针，每个探针回答一个具体问题（如工具描述是否隐藏指令、用户是否批准该操作），返回分数供宿主程序决定策略。提供 PyPI 工具投毒扫描器、Hugging Face 上的授权与记忆写入探针，以及可复现的基准测试脚本与结果文件。README 自述为 research preview，16 头共享运行时为研究代码而非 PyPI 产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一次前向传播服务多个探针，16 头共享路径较重复前向快 15.26 倍（自报基准）
- 发布工具投毒、动作授权、记忆写入三个探针，各绑定冻结骨干模型
- CPU 本地运行，首次下载模型后无需外部调用
- 支持 MCP 工具扫描、Claude Code PreToolUse hook 与 GitHub Action CI

## 适用场景

- 扫描本机已配置的 MCP 工具描述，拦截隐藏指令的投毒工具
- 在 agent 执行不可逆操作前对授权意图打分
- 在 CI 中对 PR 内的 agent 技能/工具包做安全检查

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L13: IntentProbe reads the hidden states of a small frozen language model running on a CPU (the
> L40: The model is used as a sensor, not as a judge. Detection, policy and irreversible action stay
> L91: The tool-poisoning scanner ships on PyPI. The

## 星数曲线

```mermaid
xychart-beta
    title "mcpware/IntentProbe 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-24"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-18 10 → 2026-12-24 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5236ad4228a9` · [字段定义](../../DATASET.md)*

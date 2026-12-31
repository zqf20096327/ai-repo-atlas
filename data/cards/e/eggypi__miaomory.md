# eggypi/miaomory

⭐ 6 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/eggypi/miaomory) · [官网](https://eggypi.github.io/miaomory/) · 个人维护 · 中文 README

**给 Codex 和 Claude Code 用的本地长期记忆插件**

以 MCP 服务器/插件形式为个人 Agent 提供长期记忆：Codex 与 Claude Code 共用一份本机记忆库，可跨助手检索偏好并追溯到原话，支持中英文。后台整理时把对话片段发给用户配置的模型，消耗该模型账户额度。通过向助手粘贴安装提示并按 INSTALL_FOR_AGENTS.md 步骤完成安装，提供 Mac 与 Windows 两种流程，插件本身为 Apache-2.0 许可、免费。作者报告 LongMemEval 500 题评测 93.4%，并注明各项目评测方法不同只能近似参考。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Codex 与 Claude Code 共用一份本地记忆库，支持跨助手追溯偏好原话
- 记忆文件保存在本机，中英文均支持
- 提供 24 秒演示与 Colab 复现入口，无需安装助手或配置模型密钥
- 报告 LongMemEval 评测 93.4%，按题型平均 94.8%

## 适用场景

- 在 Codex 记下的偏好，换到 Claude Code 新会话中找回原话
- 让编程助手记住个人工作习惯，减少重复交代
- 在 Colab 中换句话复现记忆检索流程

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3:  给 Personal Agent 用的长期记忆
> L5:  记住你说过的话，也记住你没明说的偏好 LongMemEval 记忆评测 93.4%，第一梯队，中英文同样出色 Codex 和 Claude Code 共用一份本地记忆库，插件免费，后台整理使用你的模型账户
> L17: 记忆文件保存在本机。后台整理时，相关对话片段会发给你配置的模型，使用该模型账户的额度。如果这次帮你省下了重复交代的工夫，欢迎给项目一颗 Star。

## 星数曲线

```mermaid
xychart-beta
    title "eggypi/miaomory 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-10", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-02 3 → 2026-12-31 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `79b6930a4172` · [字段定义](../../DATASET.md)*

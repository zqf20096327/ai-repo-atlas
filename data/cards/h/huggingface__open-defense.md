# huggingface/open-defense

⭐ 22 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/huggingface/open-defense) · 组织维护

**开发环境安全自查手册与 CLI，可由编码 agent 执行**

面向个人开发者的安全加固 playbook：包含供人阅读的 10 分钟指南、供 agent 执行的规则提示与详细步骤（Prepare/During/After），配套 open-defense 命令行工具执行只读审计、覆盖度报告（13 个区域）、逐项修复循环、定时漂移监控与沙箱自测。工具安装均做 SHA-256 校验，审计默认无模型运行，本地 LLM 仅用于可选的日志摘要。范围声明仅限自有机器与账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三份文件分工：人类指南、agent 安全规则提示、agent 详细步骤
- 确定性审计 CLI 无需模型即可运行，输出覆盖度表与报告
- 5 个固定版本开源工具的哈希锁定安装与校验（setup.sh）
- 可选 llama.cpp 本地模型，避免数据发往第三方

## 适用场景

- 审计自己开发机上机器、账号、网络与代码的安全状态
- 让编码 agent 按安全规则代为执行加固步骤
- 在不上传数据的前提下运行大型开源模型做日志摘要

## 场景标签

`网络安全` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: A simple playbook to audit and protect your own developer setup (machines, accounts, AI agents, network, code) with 
> L35:  - **Optional local model:** pass `./tools/setup.sh --with-local-model` to also install `llama.cpp` (`b13331`). You

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/open-defense 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 23
    line [11, 22, 22]
```

2026-12-31 11 → 2027-01-02 22（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `254cabd63c6f` · [字段定义](../../DATASET.md)*

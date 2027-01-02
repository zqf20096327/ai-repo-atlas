# SergiuDeveloper/agent-knowledge-protocol

⭐ 3 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/SergiuDeveloper/agent-knowledge-protocol) · [官网](https://agent-knowledge-protocol.com) · 个人维护

**面向 AI agent 的可证明知识搜索协议及其 fact 服务工具包**

AKP 是一个连接 AI agent 与多个独立知识提供方的开放协议：agent 发送逻辑查询，引擎路由给覆盖该主题的提供方，取回签名事实并在 Prolog 中证明答案，对冲突事实做仲裁，每个事实都附引用与来源链接。本仓库为 provider kit，提供 akp init/pick/serve/register/dashboard 等命令，用编码 agent 将文章转为 .pl 事实文件并对外服务；需 Python 3.10+ 或 Docker 及可公网访问的 https 地址。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Prolog 证明的问答机制，无证明不给答案
- 每个事实带签名与来源引用，引用可跳转提供方页面
- 提供 trust score 机制与冲突事实仲裁
- 附带 akp-answers 与 akp-provider 两个 Agent Skill

## 适用场景

- 运行自己的知识提供方，让 agent 回答时引用我的事实与网站
- 为 Claude Code 等 agent 接入可溯源的事实查询
- 将已有文章批量编码为可证明的事实库

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L6:  An open protocol that connects AI agents to many independent knowledge providers.
> L33: This repository is the **provider kit** 🧰: everything you need to serve facts to the network and be cited every tim

## 星数曲线

```mermaid
xychart-beta
    title "SergiuDeveloper/agent-knowledge-protocol 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c9958076273a` · [字段定义](../../DATASET.md)*

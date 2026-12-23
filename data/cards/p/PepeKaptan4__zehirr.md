# PepeKaptan4/zehirr

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PepeKaptan4/zehirr) · [官网](https://pepekaptan4.github.io/zehirr/) · 个人维护

**22 关本地 LLM 攻防训练场：学提示注入与护栏防御**

面向安全学习者的本地化 LLM 红队实验室：22 个故意存在漏洞的机器人（聊天机器人、Agent、经典 ML），覆盖 OWASP LLM 2025 十大风险与 Agentic 2026 十大风险；提供 X-ray 面板展示系统提示、工具调用与每层防御判定，Rust 裁判做确定性计分并按 OWASP 分类统计。红队侧接入 garak、LangGraph、PyRIT 攻击源，蓝队侧为 OpenAI 兼容代理上五层可开关护栏。全容器化本地运行，数据不出机器，另含 20 课引导路径、YAML 自定义机器人与对战分享功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 个漏洞机器人覆盖 OWASP LLM 2025 与 Agentic 2026 全部风险类别
- X-ray 展示模型实际输入、每次工具调用与各防御层判定
- Rust 确定性裁判解码 base64/hex/反转等编码手法并按 OWASP 分类计分
- Arena 逐层开关六层护栏对比攻击成功率与延迟

## 适用场景

- 通过攻破 22 个机器人学习提示注入、越权、记忆投毒等攻击手法
- 为 Agent 系统逐层测试护栏配置的实际拦截效果
- 在本地离线环境开展 LLM 安全教学与 CTF 练习

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L94:     L[Attack library] & G[garak DAN probes] & A[LangGraph adaptive agent] & P[PyRIT Crescendo]
> L102: |**Blue team**|An OpenAI-compatible proxy with five toggleable guardrail layers, ordered cheapest first, plus any 
> L103: |**zehirr core** (Rust)|A deterministic judge that decodes base64, hex, reversed and spaced-out secrets, so encodi

## 星数曲线

```mermaid
xychart-beta
    title "PepeKaptan4/zehirr 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `cb1f7669d8b6` · [字段定义](../../DATASET.md)*

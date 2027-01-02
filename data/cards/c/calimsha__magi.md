# calimsha/magi

⭐ 8 · Python · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/calimsha/magi) · 个人维护

**用 AI 模型执行安全评估的编排框架（harness）**

MAGI 是一个在自有 Linux 机器上运行的安全测试 harness：用户给定范围与目标后，它先以无模型代码执行端口与 Web 输入扫描，再在 Exegol 容器中为每个目标启动模型会话做漏洞测试；风险步骤执行前需用户批准，交叉厂商的模型互相评审发现项，最后生成报告与未测清单。支持 supervised/auto/ctf 三种模式，通过 Web 界面（127.0.0.1:8781）操作，模型经 pi 接任意供应商，费用由用户自担。定位实验性、单用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫描阶段不调用模型，由代码完成端口与 Web 输入测试
- 风险命令执行前先暂存并请求用户批准，跨范围主机被代码拒绝
- 不同厂商模型互相评审发现项，高/危项可获第二家评审
- supervised/auto/ctf 三种风险控制模式，运行可暂停续跑

## 适用场景

- 对自有授权范围做自动化渗透测试并产出报告
- CTF 实验室环境下的无人值守漏洞挖掘
- 外部暴露面与源码审计的安全评估流程

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: MAGI runs security tests with AI models. You give it a scope and a goal. It scans the targets, investigates what loo
> L20: - Access to a model. MAGI runs its model sessions in pi, so you can use any of pi's providers, with an API key or a
> L54: 2. It starts model sessions to test what the scans found. Each session works on one target, with a terminal in a co

## 星数曲线

```mermaid
xychart-beta
    title "calimsha/magi 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 8
    line [5, 7, 7]
```

2026-12-31 5 → 2027-01-02 7（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7ff7df3566ab` · [字段定义](../../DATASET.md)*

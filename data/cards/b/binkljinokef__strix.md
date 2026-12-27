# binkljinokef/strix

⭐ 558 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/binkljinokef/strix) · [官网](https://binkljinokef.github.io/strix/) · 个人维护

**开源 AI 渗透测试 CLI：扫描并验证应用漏洞**

以 Python CLI 形式提供的开源 AI 渗透测试工具，用于发现并修复应用漏洞。README 列出的关键机制：本地 Docker 沙箱运行、不依赖云端、对每个候选漏洞用真实 PoC 验证、支持使用自有模型或 ChatGPT 订阅，并提供 skills 供编码 agent 执行相同检查。安装方式为 git clone 源码后运行 python -m strix scan。许可证为 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 驱动的渗透测试扫描，对候选漏洞以真实 PoC 验证
- 本地 Docker 沙箱运行，无需云依赖
- 提供 skills 供编码 agent 执行相同检查

## 适用场景

- 对本地应用做漏洞扫描并获取 PoC 验证结果
- 让编码 agent 在代码库中执行相同的安全检查
- 自托管环境下运行渗透测试流程

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: **Open-source AI penetration testing tool to find and fix your app's vulnerabilities**
> L20: - Runs locally in Docker — no cloud dependency required
> L22: - Works with your own model / ChatGPT subscription

## 星数曲线

```mermaid
xychart-beta
    title "binkljinokef/strix 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 556 --> 559
    line [557, 558]
```

2026-12-26 557 → 2026-12-27 558（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `424864db7511` · [字段定义](../../DATASET.md)*

# Root0ne/Malspark

⭐ 83 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/Root0ne/Malspark) · [官网](https://malspark.com) · 个人维护

**自托管多智能体恶意软件分析平台：上传样本自动出带证据的报告**

自托管平台：上传样本后由确定性 triage pack（哈希、签名、规则引擎、字符串解码）先行固定事实，多个分析 agent 调用反编译器、反汇编器、沙箱等真实工具展开调查，经 mediator 主持的辩论与 judge 裁决输出 MITRE ATT&CK 报告（Markdown/HTML/PDF）、STIX 2.1 包、IOC feed 与检测草稿；每条声明引用证据账本中的工具调用 id。内置 default/mobile/deep_static/team_lead 等团队，工具、模型、沙箱均为配置，任意 MCP 服务器可接入工具。需 Docker Compose、Python 3.13 与 uv。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- triage pack 无模型先行、agent 辩论、judge 裁决的流水线
- 每条报告声明引用证据账本 id（如 ev_0021），可核验
- 任意 MCP 服务器可接入工具，团队/模型/沙箱皆为配置
- 输出 MITRE ATT&CK 报告、STIX 2.1、IOC feed 与检测草稿

## 适用场景

- 上传可疑样本自动生成带证据链的分析报告
- 针对 APK/DEX 用 mobile 团队做安卓样本分析
- 把报告产物接入威胁情报与检测规则流程

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L13: Malspark is an open-source, self-hosted platform for malware analysis. You
> L14: upload a sample, and a team of AI agents analyses it with real tools such as a
> L28: 2. **Analyst agents investigate with real tools:** a decompiler, a

## 星数曲线

```mermaid
xychart-beta
    title "Root0ne/Malspark 星数(近 21 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 16 --> 89
    line [22, 31, 44, 53, 58, 60, 65, 66, 68, 69, 71, 72, 73, 74, 76, 77, 80, 81, 82, 83, 83]
```

2026-11-28 22 → 2026-12-27 83（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3f1aa8c1689e` · [字段定义](../../DATASET.md)*

# binkljinokef/strix

⭐ 573 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/binkljinokef/strix) · [官网](https://binkljinokef.github.io/strix/) · 个人维护

**AI 渗透测试 CLI：对应用做漏洞检测并生成修复补丁**

开源 AI 渗透测试工具，面向应用安全团队。机制上协调多个自主 code 与 endpoint 审查 agent，在被授权的 staging 环境与隔离沙箱中检查仓库变更和在线 HTTP 服务，确认疑似授权或输入处理弱点，并产出可复现的修复补丁，可纳入常规 pull-request 流程。通过 git clone 获取源码后以 Python 模块运行，扫描可用 docker 沙箱，自托管于本机，另有 Telegram 群提供的 free beta 渠道。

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

- 多个自主 agent 协调执行代码与端点审查
- 隔离沙箱内确认授权/输入处理类弱点
- 生成可复现的修复补丁并支持 PR 检查集成
- python -m strix scan 命令行运行，支持 docker 沙箱

## 适用场景

- 上线前对应用做授权与输入处理的自动化漏洞核查
- 把 AI 渗透扫描接入团队 PR 流程做持续验证
- 自托管环境下复现弱点并获取修复补丁

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: **Open-source AI penetration testing tool to find and fix your app's vulnerabilities**
> L18: Coordinating autonomous code and endpoint reviewers across sanctioned staging environments gives application securi
> L25: python -m strix scan ./app --sandbox docker

## 星数曲线

```mermaid
xychart-beta
    title "binkljinokef/strix 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 556 --> 574
    line [557, 558, 573, 573]
```

2026-12-26 557 → 2026-12-31 573（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `44c00b766d6a` · [字段定义](../../DATASET.md)*

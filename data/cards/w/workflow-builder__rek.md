# workflow-builder/rek

⭐ 31 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/workflow-builder/rek) · 个人维护

**本地运行的安全研究控制台：给目标与范围，agent 测绘并收集证据**

REK 是面向授权安全测试的本地控制台，运行在本机 127.0.0.1，浏览器打开 Mission Control。用户提供目标与 scope，多个 agent 测绘攻击面、执行检查并收集证据，产出资源图、待复核 findings、时间线、流量记录与报告；另保留原 REK 终端扫描器与 playbook（子域名发现、存活检测、Nuclei 检查等），可选接入 Chaos/GitHub/GitLab API key。要求 Python 3.10+，仓库内置故意脆弱的练习靶场用于本地评估。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 自动测绘攻击面、运行检查并收集证据供人工复核
- Mission Control 提供 Overview/资源图/Findings/Traffic/Report 等视图
- 内置故意脆弱练习靶场（labs/rek_lab.py）供安全试跑
- 终端模式提供子域名发现、扫描菜单与三类 recon playbook

## 适用场景

- 对已授权的漏洞赏金项目执行侦察与证据收集
- 在本地靶场演练 agent 驱动的安全研究流程
- 一键跑子域名→存活→端口→Nuclei 的 recon playbook
- 用 defend 命令复核已有问题的待审队列

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: REK is a local console for authorized security research. You give it a target and scope, and its agents map the surf
> L52: |Findings|Possible issues and their evidence, waiting for your review|
> L173: |`rek_agent/`|Research console, agents and engine|

## 星数曲线

```mermaid
xychart-beta
    title "workflow-builder/rek 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 28 --> 32
    line [29, 31, 31]
```

2026-12-26 29 → 2026-12-28 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `da420e8e0de5` · [字段定义](../../DATASET.md)*

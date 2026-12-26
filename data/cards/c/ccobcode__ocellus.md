# ccobcode/ocellus

⭐ 5 · Go · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/ccobcode/ocellus) · 个人维护 · 中文 README

**自托管 AI 安全审计平台：多智能体团队执行渗透与代码审计**

自托管的 AI 安全评估与持续对抗平台：为每个目标组织分配七个专职 AI 角色（规划、侦察、验证、源码审计、复核、整理、报告），在共享 Motive 黑板上并发工作，覆盖黑盒验证、源码审计与深度内网评估。关键机制包括多平面网络拓扑与最多 8 跳的内部桥接、只读凭证探测、每组织隔离的 Docker 沙箱与受管浏览器（支持人工接管 CAPTCHAs/MFA）、容器化 Expkit 验证规则与双人审批。运行需 Docker、Node.js 22.18+、OpenSSL，数据存于 PostgreSQL，AGPL 3.0 许可。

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

- 七个专职 AI 角色在共享 Motive 黑板上并发执行审计任务
- 多平面拓扑与最多 8 跳桥接（节点/SSH/代理）访问内网
- 每组织隔离 Docker 沙箱与 Playwright 受管浏览器（可人工一键接管）
- Expkit 容器化验证规则，自定义规则经两道人工审批

## 适用场景

- 对目标组织运行黑盒验证与源码审计
- 在内网环境中做深度的多跳渗透评估
- 团队协作跟进漏洞假设并生成可复核报告

## 场景标签

`多智能体` `网络安全` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Self-hosted AI security audit platform
> L6:  Give a team of AI security experts a target organization and an audit goal to run black-box verification, source co
> L12: Ocellus equips every target organization with a complete autonomous audit stack: seven specialized AI roles divide 

## 星数曲线

```mermaid
xychart-beta
    title "ccobcode/ocellus 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4 --> 7
    line [6, 5, 5]
```

2026-12-17 6 → 2026-12-26 5（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `0d543fa7b442` · [字段定义](../../DATASET.md)*

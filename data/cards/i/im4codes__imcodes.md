# im4codes/imcodes

⭐ 896 · TypeScript · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/im4codes/imcodes) · [官网](https://im.codes) · 个人维护 · 中文 README

**自托管工作台：统一管理 AI agent、受控节点与团队协作**

自托管、源码可见（BSL 1.1）的实时工作台，将 AI 编码 agent、后端机器与团队文档统一在一个界面。核心机制：Brain 将目标拆解为依赖性 Brief 与清单，分发为隔离开的 Executor × Auditor 任务对，跨供应商执行池在限流时可切换模型；可将 NAT 后的 Linux/Windows/macOS 机器注册为受控节点执行远程命令与 GUI 自动化；内置 4K 远程桌面、ONLYOFFICE 云文档与实时协作。提供 Web、桌面安装包与移动端。声明为活跃开发的个人项目，无稳定性保证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Executor × Auditor 任务对与结构化 PASS/REWORK 收敛机制
- 跨供应商执行池：混合多个 agent 并在限流时自动切换
- NAT 后机器无需公网 IP/VPN 即可成为 AI 受控节点
- 将完成的 agent 工作转化为可检索的共享记忆（pgvector 多语言召回）

## 适用场景

- 离开工位后从手机继续监督终端里运行的编码 agent
- 用多个模型交叉审计复杂编码任务以减少单模型盲区
- 团队在自建基础设施上实时协作编程并共享上下文

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: IM.codes unifies your AI agents, computers, and team documents in one real-time workbench. **Self-hosted, source-av
> L90: It is not another AI IDE or a generic remote terminal. It is the messaging, memory, and review layer around termina
> L19: |**Task Pairs & Cross-Vendor Execution Pool (`Pair`)**|Flagship Brain decomposes goals into dependent Briefs & chec

## 星数曲线

```mermaid
xychart-beta
    title "im4codes/imcodes 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 889 --> 973
    line [964, 965, 966, 965, 897, 896, 896]
```

2026-11-20 964 → 2026-12-19 896（-68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `8b75adca3449` · [字段定义](../../DATASET.md)*

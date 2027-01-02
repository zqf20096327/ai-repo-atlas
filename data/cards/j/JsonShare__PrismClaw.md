# JsonShare/PrismClaw

⭐ 103 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/JsonShare/PrismClaw) · [官网](https://jsonshare.github.io/PrismClaw/) · 组织维护 · 中文 README

**自托管多用户企业 AI Agent 工作台，任务产出可直接交付的文档文件**

开源自托管的多用户 AI Agent 工作台，内置医疗与法律两套领域工作台：39 个专家包（33 专家+6 团队）、文件产出技能（Word/Excel/PPT/PDF）、四层记忆、定时任务、MCP 外部工具接入与多用户隔离。任务在组织自有服务器运行，交付为 Word/PDF/Excel 文件；安全机制包括沙箱隔离、敏感信息拦截、工具白名单、文件快照回滚。提供 Docker Compose 单节点部署与多 worker 高可用形态，当前为 beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 39 个内置专家包，医疗 18 个、法律 21 个，按目录计数
- 任务交付为 Word/PDF/Excel 等可直接使用的文件，含合同审查批注 PDF 与修订版 Word
- 沙箱隔离、出站敏感信息拦截、工具地址白名单、文件修改前快照一键回滚
- 内置超 120 万文件的法律知识库搜索服务（约 8.7 GB 语料随部署附带）

## 适用场景

- 医院/律所内网部署 AI 工作台，数据不出域
- 合同审查与法律文书起草，产出带风险分级与批注的文件
- 病历资料整合为中英双语译文与全景结构化记录

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5: **PrismClaw is an open-source, self-hosted, multi-user AI Agent workbench with built-in medical and legal AI experts
> L37: |Expert system|39 built-in expert packs: 33 experts + 6 teams (counted from directories under `backend/.prismclaw/e
> L43: |Integration|Web conversations survive disconnects, refreshes, and device switches; the backend exposes an OpenAI-c

## 星数曲线

```mermaid
xychart-beta
    title "JsonShare/PrismClaw 星数(近 13 点)"
    x-axis ["2026-12-10", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 0 --> 113
    line [3, 4, 13, 19, 26, 41, 45, 54, 62, 76, 82, 103, 103]
```

2026-12-10 3 → 2027-01-02 103（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d39fd34f6c91` · [字段定义](../../DATASET.md)*

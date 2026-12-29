# alexhawat/mergeCraft

⭐ 15 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/alexhawat/mergeCraft) · [官网](https://github.com/alexhawat/mergeCraft#-get-started-in-3-steps) · 个人维护

**自托管 BYOK 的 AI 代码审查 GitHub Action 与 CLI**

以 GitHub Action 和 CLI 形式运行的 PR 审查工具：PR 事件按信任分层解析后依次执行确定性分析器、review agent 与只读 verifier，输出类型化 findings，驱动行内评论、mergecraft-approval 检查与可选 SARIF 上传。凭据以 BYOK 模式由用户自备（订阅或 API key），以 GitHub Actions secret 存储。CLI 可对本地 diff/patch 离线运行同一流水线。当前为 pre-1.0 Alpha，接口与配置可能在版本间变化，审查质量尚无已发布的精确率/召回率数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 分析器 + review agent + 只读 verifier 的审查流水线，verifier 复读 Critical/Major findings
- 信任分层机制：fork PR 不接收仓库 secrets 且不运行审查
- mergecraft-approval 结构化合并门禁，作为 typed findings 的纯函数
- 支持 15+ provider 接入配置及自定义 OpenAI 兼容端点

## 适用场景

- 为仓库每个 PR 自动运行 AI 代码审查并输出合并检查
- 在本地对 diff/patch 文件离线运行审查流水线
- 用自有 LLM 订阅或 API key 控制 CI 中审查的成本与凭据

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: **AI-powered PR review as a standalone, BYOK GitHub Action.**
> L121: A pull request event resolves a **trust tier**, runs the matching **analyzers**,
> L122: then a **review agent** and a read-only **verifier** produce **typed findings**

## 星数曲线

```mermaid
xychart-beta
    title "alexhawat/mergeCraft 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-17", "2026-12-19", "2026-12-25", "2026-12-29"]
    y-axis "stars" 11 --> 16
    line [12, 13, 14, 15, 15]
```

2026-11-30 12 → 2026-12-29 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `08b1219b10e7` · [字段定义](../../DATASET.md)*

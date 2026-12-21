# discry-ai/discry-index

⭐ 3 · JavaScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/discry-ai/discry-index) · [官网](https://index.discry.ai) · 组织维护

**衡量 AI agent 从公开文档发现和理解 API 能力的基准索引与数据集**

提供 index.discry.ai 背后的锁定评测工具、扫描引擎与已发布数据：对每个 API 从公开文档出发测两个分数——Discovery（agent 能否找到机器可读文档）与 Comprehension（模型能否凭文档答对测验），合成 0-100 的 Discry Score 与分档。数据以 JSON 公开、无需密钥；另有只读 MCP 服务器供 agent 查询。任务库与答案密钥保留不发，本仓库不能重跑扫描；分数带置信区间，92% 跨档位边界。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 API 双分数：Discovery 与 Comprehension 分开度量
- 数据文件与 API 页面公开，无需 key 或账号
- 只读 MCP 服务器（discry_find / discry_profile）供 agent 调用
- 锁定哈希校验脚本 verify-lock.mjs 可核对已发布引擎

## 适用场景

- 为 agent 挑选其文档更易被正确读取的 API
- 检查自己 API 文档在 agent 视角下的缺失项
- 作为 agent-readiness 研究数据集引用

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **Scores for how well AI agents can find and understand an API from its public docs.**
> L22: The Index is an MCP server. In Claude Code:
> L103: |`data/index-v2.json`|Every published row of the Index|CC BY 4.0|

## 星数曲线

```mermaid
xychart-beta
    title "discry-ai/discry-index 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ea02f5bb0e89` · [字段定义](../../DATASET.md)*

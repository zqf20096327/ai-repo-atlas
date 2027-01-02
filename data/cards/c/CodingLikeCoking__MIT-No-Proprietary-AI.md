# CodingLikeCoking/MIT-No-Proprietary-AI

⭐ 83 · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/CodingLikeCoking/MIT-No-Proprietary-AI) · 个人维护

**排除 Claude 与闭源权重 AI 开发的 MIT 风格自定义许可证**

MIT-NPAI-1.0 是 The Shop 的 MITNC-1.0 的独立改编许可证，非上游版本且未获其背书。条款在 MIT 式授权上加入排除：禁止 Anthropic（含 Claude）以及使用该作品训练、微调、蒸馏闭源权重模型的行为，其他人可正常使用、修改、分发。README 给出在仓库中应用该许可证的步骤（下载 LICENSE 脚本、npm/Cargo/pyproject 元数据写法、README 徽章、robots.txt 爬虫排除示例），并在 FAQ 与注意事项中说明该许可证不兼容 GPL、非 OSI 批准、执法存在不确定性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MIT 式授权叠加两类排除：Anthropic/Claude 与闭源权重 AI 开发
- 提供 LICENSE 自动下载脚本与 npm/Cargo/pyproject 元数据模板
- 开源权重模型的权重仅需携带 Anthropic 排除条款（30 天公开权重要求）
- 附 robots.txt 训练排除示例（GPTBot 等）

## 适用场景

- 给个人仓库添加排除闭源 AI 训练的许可证
- 研究开放权重模型的许可边界
- 配置 robots.txt 限制 AI 爬虫抓取自托管站点

## 场景标签

 · 领域:软件许可/开源治理

## 证据(README 行号)

> L5: **MIT-style permissions with exclusions for Claude and for developing any other proprietary AI model.**
> L7: `MIT-NPAI-1.0` is an independent adaptation of MIT + NO CLAUDE (MITNC-1.0) by The Shop. It is a separate license, no
> L96: - **Source-available, not OSI Open Source or FSF Free Software.** `MIT-NPAI-1.0` excludes specific parties, which c

## 星数曲线

```mermaid
xychart-beta
    title "CodingLikeCoking/MIT-No-Proprietary-AI 星数(近 10 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 90
    line [12, 15, 18, 31, 42, 48, 67, 73, 83, 83]
```

2026-12-23 12 → 2027-01-02 83（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `31f008ee1f26` · [字段定义](../../DATASET.md)*

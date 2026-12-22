# mrconter1/vibemathed

⭐ 37 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/mrconter1/vibemathed) · [官网](https://vibemathed.com) · 组织维护

**记录被 AI 求解的数学问题的社区策展目录**

vibemathed.com 的源码仓库：一个由社区维护的网站，追踪、策展已被 AI 模型完全或部分解决的数学问题，覆盖 12 个数学领域共 1,546 条条目，每条标注结果、状态、验证阶梯（从 Lean 内核校验到有争议）、AI 贡献层级与显著性分数。提交经策展人审核后发布，附公开队列与变更日志。数据集通过 API 提供，站点代码基于 Next.js + CockroachDB，可本地部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1,546 条条目按验证阶梯与 AI 贡献层级标注
- Frontiers 机制追踪矩阵乘法指数、素数间隔等量的演进阶梯
- 附带 Lean 证明仓库的自动重建验证工作流（verify-lean.yml）
- 全量数据集可通过 /api/dataset 获取，内容按 CC BY 4.0 授权

## 适用场景

- 查找某个数学问题是否已被 AI 模型解决及证据来源
- 提交或审核 AI 求解数学问题的条目
- 以 API 形式批量获取 AI 数学成果数据集

## 场景标签

`精选清单` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **vibemathed.com** is a community of mathematicians
> L4: and enthusiasts tracking, curating and cataloguing the mathematical problems
> L5: that have been solved, fully or partially, by AI models - from famous

## 星数曲线

```mermaid
xychart-beta
    title "mrconter1/vibemathed 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-02", "2026-12-10", "2026-12-22"]
    y-axis "stars" 31 --> 38
    line [32, 35, 36, 37, 37]
```

2026-11-23 32 → 2026-12-22 37（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9a8bb7e1df7d` · [字段定义](../../DATASET.md)*

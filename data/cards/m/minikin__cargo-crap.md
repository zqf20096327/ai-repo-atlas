# minikin/cargo-crap

⭐ 439 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/minikin/cargo-crap) · 个人维护

**为 Rust/TS/JS 代码计算 CRAP 分数、定位复杂未测函数的工具**

cargo-crap 与 crapts 分别计算 Rust 与 TypeScript/JavaScript 函数的 CRAP 分数（圈复杂度与行覆盖率的组合公式），从 LCOV 或 Istanbul 覆盖文件读取数据，不运行测试本身。支持本地报告、CI 门禁（基线回归、变更函数门）、PR 评论、SARIF 上传与六项结构信号；自 0.6.0 起可列出结构重复的函数组，并可通过 TypeSafe 或 OpenAI 对重复对做分类裁定，该功能需配置开启。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 计算 CRAP 分数：comp² × (1−cov/100)³ + comp，定位复杂且未测的函数
- 读取 LCOV（Rust）或 LCOV/Istanbul JSON（TS/JS），不运行测试
- CI 门禁：阈值失败、基线回归、变更函数门与 PR 评论
- 结构重复函数分组，可选 TypeSafe/OpenAI 三问 triage

## 适用场景

- 在 CI 中当 CRAP 分数越过阈值或上升时使构建失败
- 查看代码库中哪些复杂函数缺少测试覆盖
- 找出结构重复的函数并判断是否值得合并

## 场景标签

 · 领域:开发工具/代码质量分析

## 证据(README 行号)

> L18: cargo-crap and crapts find the functions that are both complex and
> L185: triage on, a model from TypeSafe (the default)
> L201: Triage sends both function bodies to the provider you pick, so it stays off

## 星数曲线

```mermaid
xychart-beta
    title "minikin/cargo-crap 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-05"]
    y-axis "stars" 428 --> 440
    line [431, 429, 432, 433, 434, 435, 436, 437, 438, 439, 439]
```

2026-11-02 431 → 2026-12-05 439（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `32fa22fb28ed` · [字段定义](../../DATASET.md)*

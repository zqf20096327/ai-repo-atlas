# minikin/cargo-crap

⭐ 445 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/minikin/cargo-crap) · [官网](https://crates.io/crates/cargo-crap) · 个人维护

**给 Rust/TS/JS 开发者计算 CRAP 分数找出复杂且未测试的函数**

cargo-crap 与 crapts 依据 CRAP 公式（圈复杂度与行覆盖率的组合）为 Rust 及 TypeScript/JavaScript 代码打分，定位既复杂又缺测试的函数。工具本身不运行测试，读取 cargo-llvm-cov 等生成的 LCOV 或 Istanbul 覆盖率文件；支持 CI 中按阈值或基线阻断 PR、变更函数门禁、重复代码分组检测，可选接入 TypeSafe 或 OpenAI 对重复对做三问分诊。提供终端表格、markdown、pr-comment、JSON/SARIF 等输出，并附带面向编码 agent 的离线指南。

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

- CRAP 公式打分：comp² × (1−cov/100)³ + comp，排序输出最差函数
- PR 门禁：基线对比、--base 变更函数门禁、回归失败检测
- 重复代码结构分组与可选 LLM 分诊（TypeSafe/OpenAI），不改分数与退出码
- GitHub Action 一步集成，复杂度可静态推断时跳过覆盖率运行

## 适用场景

- 在 CI 中阻断引入复杂且未测试函数的 PR
- 让编码 agent 按指南找到风险最高的未测试函数并补测试
- 对 AI 生成代码中的重复函数做分组与分诊
- 统计 PR 中可跳过覆盖率运行以加速流水线的比例

## 场景标签

 · 领域:开发工具/代码质量

## 证据(README 行号)

> L18: cargo-crap and crapts find the functions that are both complex and
> L22: with `oxc`. Run either locally to see where tests are missing, or in CI to
> L254: triage on, a model from TypeSafe (the default)

## 星数曲线

```mermaid
xychart-beta
    title "minikin/cargo-crap 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-24"]
    y-axis "stars" 435 --> 445
    line [436, 437, 438, 439, 440, 442, 444, 444]
```

2026-11-25 436 → 2026-12-24 444（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a91aaac16cca` · [字段定义](../../DATASET.md)*

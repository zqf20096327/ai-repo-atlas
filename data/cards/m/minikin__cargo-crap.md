# minikin/cargo-crap

⭐ 444 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/minikin/cargo-crap) · 个人维护

**为 Rust/TS/JS 函数计算 CRAP 分数，找出复杂且无测试的代码**

提供两个命令行工具：cargo-crap 基于 syn 解析 Rust 代码，crapts 基于 oxc 解析 TypeScript/JavaScript 代码，结合 LCOV（或 Istanbul JSON）覆盖率文件按公式计算每个函数的 CRAP 分数，标记复杂且未覆盖的函数。支持基线对比的回归门禁、变更函数门禁、GitHub Action 在 PR 中评论并失败构建、SARIF 上传，以及结构相同的重复函数分组。可选开启 LLM triage（TypeSafe 默认或 OpenAI）对重复函数回答三个分类问题；该功能默认关闭，需配置 API key。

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

- CRAP 分数公式：复杂度平方乘以未覆盖率，输出可排序的函数表格
- CI 门禁：回归基线门禁与无需基线的变更函数门禁，GitHub Action 一步接入
- 重复函数结构分组，可用 TypeSafe/OpenAI 模型做 triage（默认关闭，不改分数与退出码）
- 六个结构信号（嵌套深度、长度、bumps、条件复杂度、stub、panic 点）及 uncovered 行提示

## 适用场景

- 在 PR 中拦截分数超阈值或上升的函数
- 找出 AI 生成代码中复杂且无测试覆盖的函数
- 对重复函数分组并判断哪些值得合并

## 场景标签

 · 领域:开发工具/代码质量

## 证据(README 行号)

> L22: with `oxc`. Run either locally to see where tests are missing, or in CI to
> L234: Triage sends both function bodies to the provider you pick, so it stays off
> L235: until `.cargo-crap.toml` sets `[duplicates.triage] enabled = true` and that

## 星数曲线

```mermaid
xychart-beta
    title "minikin/cargo-crap 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-23"]
    y-axis "stars" 434 --> 445
    line [435, 436, 437, 438, 439, 440, 442, 444, 444]
```

2026-11-24 435 → 2026-12-23 444（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f0deb5acd46c` · [字段定义](../../DATASET.md)*

# minikin/cargo-crap

⭐ 448 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/minikin/cargo-crap) · [官网](https://crates.io/crates/cargo-crap) · 个人维护

**为 Rust/TS/JS 代码计算 CRAP 分数并拦截未测复杂函数**

两个静态分析 CLI：cargo-crap 用 syn 解析 Rust，crapts 用 oxc 解析 TypeScript/JavaScript，读取 LCOV 或 Istanbul 覆盖率文件，按 CRAP 公式（圈复杂度平方乘未覆盖率加权）为函数打分，输出排序报告；可在 CI 中以阈值、基线回归或变更函数门禁使构建失败。附带重复结构分组检测与可选的模型分诊（TypeSafe 默认、OpenAI 可选），并提供供编码 agent 使用的离线指南与 JSON 输出。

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

- 读取 LCOV/Istanbul 覆盖率，输出按 CRAP 分数排序的函数报告
- CI 门禁三种模式：阈值、保存基线回归、针对变更函数的 --base 比较
- --duplicates 对相同结构函数分组，可用 TypeSafe/OpenAI API 分诊三类重复
- 提供 agent-guide.md 与 --agent-guide 离线打印，JSON 格式供编码 agent 使用

## 适用场景

- 在 CI 中拦截分数超阈或上升的未测复杂函数
- 让编码 agent 按指南找出风险最高的未测函数并补测试
- 分组检测重复代码并判断哪些重复值得合并
- 跳过无需覆盖率的拉取请求检查以缩短 CI 时间

## 场景标签

 · 领域:开发工具/代码质量

## 证据(README 行号)

> L18: cargo-crap and crapts find the functions that are both complex and
> L250: `--duplicates` lists functions with the same structure, and it needs no
> L254: triage on, a model from TypeSafe (the default)

## 星数曲线

```mermaid
xychart-beta
    title "minikin/cargo-crap 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 438 --> 449
    line [439, 440, 442, 444, 445, 446, 447, 448, 448]
```

2026-12-04 439 → 2027-01-02 448（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `879d80c7fd3f` · [字段定义](../../DATASET.md)*

# gmlewis/gep

⭐ 44 · Go · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/gmlewis/gep) · [官网](https://pkg.go.dev/github.com/gmlewis/gep/v2) · 个人维护

**Go 语言的基因表达式编程引擎：演化搜索生成程序与模型**

面向科学与工程搜索的类型化基因表达式编程（GEP）引擎，按 core/evolution/problems/codegen 分层组织：定义类型化基因与基因组，运行可配置突变、重组、移位、选择与终止条件的种群演化搜索，并可通过语法后端将演化出的 Karva 表达式渲染为 Go 等源代码。附带应用设计管线（演化→解码→约束→验证→提升→导出→检查点）覆盖电路、体素、控制三域示例，支持种子化可复现实验。旧 gene/genome 包仅为兼容层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 类型化 GEP 表示与随机基因组构造（core 包）
- 可配置算子的种群演化搜索与逐代统计
- grammar 后端将演化程序渲染为 Go 等源代码
- 种子化确定性重放与实验参数记录规范

## 适用场景

- 做符号回归实验拟合布尔或浮点任务
- 从演化基因组生成 Go 源代码
- 以种子化可复现方式跑演化算法实验
- 探索 Gymnasium 风格的离散动作空间环境实验

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: `github.com/gmlewis/gep/v3` is a typed Gene Expression Programming engine for
> L10:  recombination, transposition, selection, statistics, and termination
> L13: - `codegen` renders evolved Karva programs through optional grammar backends

## 星数曲线

```mermaid
xychart-beta
    title "gmlewis/gep 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-12-31 44 → 2027-01-02 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0884ba80eb9a` · [字段定义](../../DATASET.md)*

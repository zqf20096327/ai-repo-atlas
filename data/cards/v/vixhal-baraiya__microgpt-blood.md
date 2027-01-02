# vixhal-baraiya/microgpt-blood

⭐ 150 · MIT · 推送 2026-12-24 · [GitHub](https://github.com/vixhal-baraiya/microgpt-blood) · 个人维护

**纯 Blood 语言零依赖实现的字符级 GPT 训练与生成**

用 Blood 语言单文件实现的字符级 transformer：含前向传播、反向传播、Adam 优化与采样，仅依赖 std，无第三方库。默认在约 32k 个名字数据集上训练（亚秒级）并生成新名字，也可对任意按行组织的语料训练。模型规模 4192 参数（单层、四头、16 维嵌入、16 字符上下文）。构建需 Blood 0.0.22 与 Clang 16+，测试将梯度与有限差分逐项对照校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Blood 文件实现前向传播、反向传播、Adam 与采样，零第三方依赖
- 默认数据集约 32k 名字亚秒级训练完成
- 测试用有限差分校验每个矩阵梯度
- 单线程解码约每秒 1000 万 token（Apple M5 Pro 数据）

## 适用场景

- 在任意按行组织的文本语料上训练小型字符级语言模型
- 学习 transformer 前向/反向传播的最简实现
- 阅读其解码性能优化文档了解提速方法

## 场景标签

`模型训练` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L6: A character-level transformer with forward pass, backprop, Adam and
> L8: names in under a second and generates new ones.

## 星数曲线

```mermaid
xychart-beta
    title "vixhal-baraiya/microgpt-blood 星数(近 8 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 18 --> 157
    line [29, 97, 116, 130, 140, 143, 146, 146]
```

2026-12-25 29 → 2027-01-02 146（+117）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `bd52531c31fb` · [字段定义](../../DATASET.md)*

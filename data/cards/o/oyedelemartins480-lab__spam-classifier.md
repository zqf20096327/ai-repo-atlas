# oyedelemartins480-lab/spam-classifier

⭐ 3 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/oyedelemartins480-lab/spam-classifier) · 个人维护

**零依赖纯 Python 朴素贝叶斯垃圾短信分类器**

用约 100 行纯 Python 从零实现的朴素贝叶斯垃圾短信过滤器，无第三方依赖，无需 GPU。附带 5,574 条真实短信数据（SMS Spam Collection），支持命令行训练（train 命令）与 Python API 调用，逐条在线学习以支持"标记为垃圾"场景。README 说明按阈值调节精确率/召回率权衡（默认 0.9），并提示数据集中重复样本的处理方式与适用地域局限。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖纯 Python 实现（约 100 行），无需 GPU
- 训练与测试分离去重，并有测试保证两侧无交集
- 输出每个判定的线索词及贡献方向
- 支持逐条在线学习与 threshold 阈值调节

## 适用场景

- 学习朴素贝叶斯文本分类的完整实现细节
- 对短信/短文本做垃圾信息检测
- 集成在线学习实现用户标记式过滤

## 场景标签

 · 领域:机器学习/文本分类

## 证据(README 行号)

> L5: You don't need a library or a GPU to build a spam filter that works. You need counting and one formula. This is abou
> L22: Do that for every word and multiply. That's **Naive Bayes**. It's naive because it treats words as unrelated, as if

## 星数曲线

```mermaid
xychart-beta
    title "oyedelemartins480-lab/spam-classifier 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [4, 3, 3]
```

2026-12-18 4 → 2027-01-02 3（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ff973a2e4f5d` · [字段定义](../../DATASET.md)*

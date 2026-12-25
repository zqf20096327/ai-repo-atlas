# n3integration/classifier

⭐ 44 · Go · Apache-2.0 · 推送 2026-11-19 · [GitHub](https://github.com/n3integration/classifier) · 个人维护

**给 Go 开发者提供通用文本分类库**

以 Go 库形式提供的通用文本分类器，实现朴素贝叶斯与 k 近邻两种算法。支持从 io.Reader 或 string 读取输入进行训练与分类，接受 context.Context 以支持取消操作。k-NN 路径将文档编码为稀疏词权重向量（Binary/BagOfWords/TermFrequency/LogNorm 四种权重方案），以 CSR 风格矩阵存储，内存随文档长度而非词表规模扩展。README 附基准测试与留一交叉验证的准确率数据，并声明样本量小、仅作 sanity check。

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

- 朴素贝叶斯与 k-NN 两种分类算法
- k-NN 文档编码为稀疏词权重向量（CSR 风格矩阵存储）
- 支持 io.Reader 与 string 两种输入方式及 context 取消
- 内置基准测试与留一交叉验证评估流程

## 适用场景

- 在 Go 项目中训练并分类文本数据
- 对新闻文章等短文本做业务/体育类别的自动归类
- 需要可控内存占用的稀疏文本向量编码

## 场景标签

 · 领域:机器学习/自然语言处理

## 证据(README 行号)

> L2: General purpose text classifier (naïve bayes, k-nearest neighbors)
> L18: There are two methods of classifying text data: `io.Reader` or `string`. To classify strings, use the `TrainString`

## 星数曲线

```mermaid
xychart-beta
    title "n3integration/classifier 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-19", "2026-12-25"]
    y-axis "stars" 42 --> 45
    line [43, 44, 44]
```

2026-11-26 43 → 2026-12-25 44（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `6f73819de776` · [字段定义](../../DATASET.md)*

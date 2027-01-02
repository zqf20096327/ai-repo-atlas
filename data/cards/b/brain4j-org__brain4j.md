# brain4j-org/brain4j

⭐ 127 · Java · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/brain4j-org/brain4j) · [官网](https://brain4j.org) · 组织维护

**Java 开发者的轻量深度学习框架**

面向 Java 平台的深度学习框架，要求 Java 22 及以上版本。通过 Maven Central 与自有仓库发布，供在纯 Java 中实现机器学习方案的开发者使用。仓库提供 MNIST 数字分类训练与 GPT-2 文本补全两个可运行示例，默认使用 CPU，安装 Slang 编译器后可切换到 Metal 或 CUDA 设备运行 GPU。示例会访问 Hugging Face 获取元数据并缓存到本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Java 实现的深度学习框架，通过 Maven Central 与自有仓库分发
- 提供 MNIST 训练与 GPT-2 补全两个可运行示例
- 安装 slangc 后可在 Metal 或 CUDA 设备上以 GPU 运行
- 包含前馈神经网络与线性代数相关能力

## 适用场景

- 在 Java 项目中训练和运行神经网络模型
- 在 JVM 环境中加载 GPT-2 进行文本补全
- 在无 Python 技术栈的团队中实现机器学习方案

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L10: Brain4J is a lightweight, performant & open-source deep learning framework for Java.
> L34: Run these commands from the repository root with JDK 22 installed. Both examples use the CPU by default.

## 星数曲线

```mermaid
xychart-beta
    title "brain4j-org/brain4j 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2027-01-02"]
    y-axis "stars" 124 --> 127
    line [125, 126, 126]
```

2026-12-04 125 → 2027-01-02 126（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8e6217005379` · [字段定义](../../DATASET.md)*

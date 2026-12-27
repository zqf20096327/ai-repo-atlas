# brain4j-org/brain4j

⭐ 126 · Java · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/brain4j-org/brain4j) · [官网](https://brain4j.org) · 组织维护

**Java 开发者的轻量级深度学习框架**

Brain4J 是面向 Java 的开源深度学习框架，要求 Java 22 及以上版本。用户通过 Maven 仓库引入依赖后训练神经网络（如 MNIST 数字分类），也可加载 GPT-2 模型进行文本补全。默认在 CPU 上运行，安装 Slang 编译器后可切换到 Metal 或 CUDA 设备上的 GPU 执行。示例通过 Gradle 命令运行，会从 Hugging Face 拉取模型元数据并缓存到本地。GitHub wiki 仅含 2.0 旧文档且已标记废弃，当前文档以 3.0 版独立文档为准。采用 Apache 2.0 许可证。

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

- 纯 Java 实现的深度学习框架，通过 Maven Central 及自有仓库分发
- 内置示例：MNIST 训练与 GPT-2 交互式文本补全
- CPU 默认运行，支持经 Slang 编译器使用 Metal/CUDA GPU

## 适用场景

- 在 JVM 技术栈中训练和推理神经网络
- 在 Java 应用中集成 GPT-2 文本生成能力
- Java 环境下进行机器学习教学与实验

## 场景标签

`模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: Brain4J is a lightweight, performant & open-source deep learning framework for Java.
> L34: Run these commands from the repository root with JDK 22 installed. Both examples use the CPU by default.

## 星数曲线

```mermaid
xychart-beta
    title "brain4j-org/brain4j 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-05", "2026-12-27"]
    y-axis "stars" 124 --> 127
    line [125, 126, 126]
```

2026-11-28 125 → 2026-12-27 126（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `24594ea3b62a` · [字段定义](../../DATASET.md)*

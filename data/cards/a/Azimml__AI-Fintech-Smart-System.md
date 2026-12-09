# Azimml/AI-Fintech-Smart-System

⭐ 11 · Jupyter Notebook · MIT · 推送 2026-07-24 · [GitHub](https://github.com/Azimml/AI-Fintech-Smart-System) · 个人维护

**金融客服场景的意图分类聊天机器人（Python 包）**

面向金融科技客服的意图分类聊天机器人：将用户消息分词、词形还原后编码为词袋向量，输入 Keras 前馈网络输出 12 个预定义意图的概率，超过置信阈值即返回该意图的配置回复。项目以两个 Jupyter notebook 为训练与交互入口，可复用逻辑抽取为 `finbot` Python 包，提供 CLI 与测试套件；训练数据来自 `intents.json`，推理消费 h5 模型与词表 pickle 文件。回复为硬编码示例数据，无对话上下文，词表较小且单标签输出。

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

- 12 个金融客服意图的固定集合分类（余额、激活卡片、锁卡等）
- 词袋向量 + Keras 前馈网络（128/64/softmax，SGD Nesterov）
- 训练与推理以 notebook 为主入口，逻辑抽取为可测试的 finbot 包与 CLI
- 测试套件离线运行，TensorFlow/NLTK 缺失时自动跳过

## 适用场景

- 搭建金融客服意图分类的原型或学习项目
- 以 notebook 复现模型训练并替换 intents.json 自定义意图
- 通过 CLI 或 Python 包对单条消息做意图识别

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: An intent-classification chatbot for fintech customer support. Given a customer
> L25: 3. **Classification** — the bag-of-words vector is fed to a trained Keras
> L90: Open and run `train_chatbot.ipynb` top to bottom. It reads `intents.json`,

## 星数曲线

```mermaid
xychart-beta
    title "Azimml/AI-Fintech-Smart-System 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-09"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-05 11 → 2026-12-09 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2f986bb459bf` · [字段定义](../../DATASET.md)*

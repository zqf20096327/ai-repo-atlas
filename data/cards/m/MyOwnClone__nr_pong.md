# MyOwnClone/nr_pong

⭐ 5 · Jupyter Notebook · MIT · 推送 2026-12-26 · [GitHub](https://github.com/MyOwnClone/nr_pong) · [官网](https://myownclone.github.io/nr_pong/paper.html) · 个人维护

**用神经网络复刻 Pong 街机游戏的端到端研究与演示项目**

项目先用 PyGame 手写确定性版 Pong 游戏以生成训练数据集，再用 PyTorch 训练渲染模型与物理模型，之后用推理代码与桌面 UI 应用运行模型来复现原游戏的画面与行为，并提供导出 ONNX 后在浏览器中游玩的网页查看器。包含数据生成、训练 notebook、推理应用与数据集下载，附论文链接。作者声明全程无编码代理或 LLM 参与；README 记录了训练在 RTX5090 上耗时数日等资源开销。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从确定性游戏生成数据集、训练到推理的端到端流程
- 渲染与物理两个模型分别复刻画面与球体行为
- 支持导出 ONNX 并在浏览器中运行游玩
- 提供数据集下载与 WandB 训练曲线链接

## 适用场景

- 复现用神经网络模拟经典街机游戏的完整流程
- 学习图像渲染模型与物理模型的训练方法
- 在浏览器中体验神经网络驱动的 Pong

## 场景标签

`模型训练` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L24: - It shows this emulation process end to end, from writing the deterministic version of the game to generate the tr
> L26: - Users can observe the “template” PyGame’s code, generate a training dataset using that template game, train the m

## 星数曲线

```mermaid
xychart-beta
    title "MyOwnClone/nr_pong 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-27 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3991d7c32490` · [字段定义](../../DATASET.md)*

# whoashish115/meloryn-world

⭐ 16 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/whoashish115/meloryn-world) · 个人维护

**用 180M 扩散世界模型逐帧生成的像素风平台跳跃游戏**

包含一个原创 2D 平台跳跃游戏与一个动作条件世界模型：180M 参数扩散 transformer 加 1.7M 参数调色板 tokenizer，根据过去 31 帧与玩家输入在神经网络内生成下一帧，不依赖游戏引擎。训练采用在线生成的 9500 万帧、无存储数据集，单张 RunPod H100 可复现完整训练流程。仓库同时提供真实游戏、窗口/浏览器运行模型推理、评估套件与训练脚本，代码、美术与权重以 Apache 2.0 发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 动作条件世界模型：31 帧上下文 + 玩家输入生成下一帧，无需游戏引擎
- 训练 38 H100 等效 GPU 小时、成本约 $110，单卡 RunPod H100 管线可复现
- 提供评估套件：多帧前瞻像素精度、主角重建精度、按键反应与游戏事件
- 浏览器可玩演示与真实游戏/模型生成并排对比模式

## 适用场景

- 在浏览器中游玩由神经网络逐帧生成的平台跳跃游戏
- 复现或改造世界模型的训练与评估流程
- 研究扩散 transformer 在交互式视频生成上的机制

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L18: Meloryn is an original 2D platformer featuring a heroine named Lumi, eight unique worlds, and a final boss, alongsi
> L5:  An original 2D platformer, dreamed frame by frame by a 180M-parameter world model.

## 星数曲线

```mermaid
xychart-beta
    title "whoashish115/meloryn-world 星数(近 5 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 8 --> 17
    line [9, 13, 15, 16, 16]
```

2026-12-26 9 → 2027-01-02 16（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `94d883e8f4a0` · [字段定义](../../DATASET.md)*

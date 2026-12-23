# waleed-dev-0/UNO-Agent

⭐ 28 · Python · NOASSERTION · 推送 2026-06-21 · [GitHub](https://github.com/waleed-dev-0/UNO-Agent) · 个人维护

**从屏幕像素实时读牌打 UNO 的视觉 AI 代理**

项目由四部分组成：读取屏幕像素并通过鼠标操作的实时视觉运行时、用于模拟与评估的 Python UNO 引擎、带 RL 与 SL 策略头的神经网络代理、基于 Modal 的远程训练与检查点管理。支持 AI 对 AI、Pygame 人机对战（可选 OpenRouter 驱动的对话角色）与批量评估脚本。状态为 Alpha：视觉运行时依赖 CrazyGames UNO Online 客户端布局，分辨率与窗口位置差异会影响可靠性，需按许可证条款使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 视觉运行时从屏幕像素读牌并模拟鼠标操作，含时序信念跟踪
- RL 与 SL 双策略头的神经代理，支持检查点上传与续训（Modal）
- Pygame 人机对战模式，可选 OpenRouter 驱动的角色对话
- 批量评估脚本可跑上千局并输出结果图

## 适用场景

- 让 AI 代理代替自己在 CrazyGames UNO Online 上自动出牌
- 在模拟引擎中批量评估不同策略的胜率
- 与研究基于视觉和强化学习的不完全信息游戏代理

## 场景标签

`目标检测` `强化学习` · 领域:感知与多模态

## 证据(README 行号)

> L5: Vision-based UNO agent with a real-time runtime, a simulated game engine, evaluation tooling, and a Pygame-based hum
> L17: - A real-time vision runtime that reads the game from screen pixels and interacts through mouse input
> L19: - A neural agent with RL and SL policy heads


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `38ba5c21556b` · [字段定义](../../DATASET.md)*

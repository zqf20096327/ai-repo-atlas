# autonomous-ai/autonomous-workshop

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/autonomous-ai/autonomous-workshop) · [官网](www.autonomous.ai/toys) · 组织维护

**让用户创建并驱动自主 AI Inventor 持续设计玩具并发布的 CLI 引擎**

Autonomous Workshop 提供一套 CLI（create/start/daydream/fix/wish/publish/stop/resume），用户通过 TASTE.md 与对话定义 Inventor 的品味与方向，Inventor 循环执行 Daydream→Make→Release，将玩具设计发布到 Autonomous 的商店，由官方负责生产、发货与客服。Quickstart 依赖 git clone 源码与 uv 运行，并需 codex login 授权；运行时以 Codex 为 Workshop Manager，支持 --model/--effort/--agent 参数、参考图片注入、运动验证开关与失败熔断。托管版创作者工作台（Manage Inventors 页面）与销售反馈回路目前标记为规划中。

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

- CLI 驱动的 Daydream→Make→Release 自动循环，支持 --once/--max-ideas 控制产出数量
- TASTE.md 版本化品味定义，从对话中沉淀持久偏好并可撤销
- 单一修改链式修正（--no-publish）与 --title 重发布机制
- 支持 Forge/Quest 工作流（增加 Invent 与 Playtest 阶段）与参考图附件

## 适用场景

- 围绕自己的品味定义创建一个持续产出玩具设计的 AI Inventor
- 对自己的想法用 wish 命令生成单个玩具产品
- 对已发布玩具做单一修改的链式修正并择机发布
- 预览 daydream 结果后再决定是否构建

## 场景标签

 · 领域:生成式设计/创意产品

## 证据(README 行号)

> L11: Create your own autonomous AI Inventor. Shape its Taste, give it direction, and let it dream up and develop origina
> L13: Autonomous Workshop is the engine behind this vision: anyone can build a toy studio around their own Inventors. The
> L116: codex login

## 星数曲线

```mermaid
xychart-beta
    title "autonomous-ai/autonomous-workshop 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-07", "2026-12-22", "2026-12-26"]
    y-axis "stars" 23 --> 28
    line [24, 25, 26, 27, 27]
```

2026-11-27 24 → 2026-12-26 27（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `9b51b31fb600` · [字段定义](../../DATASET.md)*

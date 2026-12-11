# ironbee-ai/ironbee-gamer

⭐ 10 · TypeScript · NOASSERTION · 推送 2026-10-07 · [GitHub](https://github.com/ironbee-ai/ironbee-gamer) · [官网](https://ironbee.ai) · 组织维护

**让 LLM 训练的决策引擎自动玩浏览器小游戏**

打开浏览器游戏，把页面内容读成小型 JSON 状态，交由决策引擎逐步选择操作；不需要游戏提供 API 或钩子。分工上，LLM（通过 Claude Code CLI 或 Codex CLI 调用）作为训练器编写特征提取逻辑与规则，本地引擎 Laya 将规则蒸馏为模型执行，托管引擎 Jev 按文本规则决策。提供本地 Web UI 观察每步决策与概率，内置 11 个游戏及训练历史，支持通过 Hugging Face 仓库导入导出训练成果（每游戏约 700 MB），训练只在变强时保留新版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 训练器（Claude Code / Codex CLI）编写规则，本地引擎 Laya 蒸馏学习后实时决策
- 通用感知适配器：2D canvas、Phaser/PixiJS/Cocos、像素色格或页面代码读取
- UI 内四步引导添加新游戏，训练带进度、回归测试与版本回退
- Hugging Face 共享库：下载即玩（sha256 校验、单 commit 读取）

## 适用场景

- 让 AI 自动游玩 Chrome Dino、Flappy Bird 等内置浏览器游戏
- 通过引导流程把自己的网页游戏接入并训练
- 下载社区在 Hugging Face 上分享的已训练游戏直接运行
- 观察每步决策的状态、动作与概率以研究游戏 AI

## 场景标签

`浏览器自动化` `模型训练` · 领域:效率与自动化

## 证据(README 行号)

> L7: IronBee Gamer opens a browser game, reads what the page draws into a small JSON state, and asks a
> L28: - **The trainer (an LLM through a coding-agent CLI: the Claude Code CLI or the Codex CLI, chosen with the UI's Trai
> L31: - **The decision engine** makes every live decision by applying those rules to the state.

## 星数曲线

```mermaid
xychart-beta
    title "ironbee-ai/ironbee-gamer 星数(近 4 点)"
    x-axis ["2026-10-18", "2026-11-08", "2026-12-09", "2026-12-11"]
    y-axis "stars" 6 --> 11
    line [7, 8, 10, 10]
```

2026-10-18 7 → 2026-12-11 10（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `c98806954333` · [字段定义](../../DATASET.md)*

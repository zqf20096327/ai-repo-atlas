# LeanEntropy/make-it-a-game

⭐ 19 · MIT · 推送 2026-12-20 · [GitHub](https://github.com/LeanEntropy/make-it-a-game) · 个人维护

**给编码 agent 的游戏开发指令文档：让图片+想法生成可玩小游戏**

一组 Markdown 指令文件（MakeItAGame.md 与 pd-playbook.md），交给 Claude、Codex、Gemini 等编码 agent 后，将图片或想法转化为可玩的游戏版本，并按游戏循环、手感、深度、视觉、声音等阶段推进。内置检查步骤：颜色校验脚本、逐阶段通过/失败门槛、视觉与原图的数值对比，未执行的检查标注为 unrun。作者声明尚未在浏览器游戏之外的平台测试，默认不产生付费服务开销。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个 Markdown 文件驱动任意编码 agent 生成可玩游戏
- 逐阶段检查门与颜色校验脚本
- 与原图做并排及数值化对比并重建画面
- 未运行的检查项标注为 unrun

## 适用场景

- 用一张图片让新发布的模型生成一个可反复玩的游戏
- 为已有游戏项目追加玩法打磨流程
- 在不付费的前提下让 agent 构建浏览器小游戏

## 场景标签

`提示工程` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L5: Give **MakeItAGame.md** to any coding agent (Claude, Codex, Gemini and others) with a picture or an idea, and it bui
> L26: |MakeItAGame.md|The brief. It turns your picture or idea into a short game description, then takes the agent from a

## 星数曲线

```mermaid
xychart-beta
    title "LeanEntropy/make-it-a-game 星数(近 9 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 8 --> 19
    line [9, 10, 11, 12, 14, 15, 17, 18, 18]
```

2026-12-21 9 → 2027-01-02 18（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ecc1fb1df0b8` · [字段定义](../../DATASET.md)*

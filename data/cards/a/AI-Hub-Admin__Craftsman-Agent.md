# AI-Hub-Admin/Craftsman-Agent

⭐ 47 · Python · 推送 2026-12-25 · [GitHub](https://github.com/AI-Hub-Admin/Craftsman-Agent) · [官网](https://craftsman-agent.aiagenta2z.com) · 组织维护

**把创意转为3D拼装图纸与按需制造商品的 Agent 平台**

面向用户与 Agent 的创意转化平台：从文本提示或参考图生成乐高/Minecraft 分步拼装图纸、拼豆图案、Tesla 车贴、首饰/服装/包/鞋设计、海报与社交媒体图片等 20+ 技能输出；3D 生成调用 Tripo/Meshy 等外部 API（经 OneKey Agent Gateway 路由）。数字资产可发布到 Gallery 与 Marketplace，并对接按需制造/按需印刷平台生产实体商品。两个核心技能提供 TypeScript 与 Python 版本，支持 API、Skills、CLI、MCP 四种调用方式，可用 agtm 或 vercel skills 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20+ Agent 技能：3D/玩具/首饰/服装/海报/社交帖等生成器
- 乐高与 Minecraft 文本/图像转分步拼装图纸
- 数字资产发布到 Gallery 与 Etsy 式 Marketplace，对接 MOD/POD 制造平台
- generate_lego_build_plan 等技能提供 API、Skills、CLI、MCP 四种调用方式

## 适用场景

- 把一个创意提示生成乐高/Minecraft 分步拼装说明
- 设计首饰、服装、鞋包等并下单按需制造实体产品
- 为 Agent 接入 MCP 调用生成技能
- 生成海报、社交媒体帖等营销图片素材

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: 20+ active Agents and Skills are release: Image Generator, 3D Generator, Toy Generator, Perler Beads Pindou Art Desi
> L17: |3d-generator|AI Generated 3D Models using SOTA APIs such as Tripo/Meshy/TripoSR/etc served on OneKey Agent Gateway
> L104: |generate_lego_build_plan|API, Skills, CLI, MCP|Call Craftsman Agent API OneKey Router to generate a LEGO 3D step-

## 星数曲线

```mermaid
xychart-beta
    title "AI-Hub-Admin/Craftsman-Agent 星数(近 17 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 20 --> 49
    line [22, 27, 28, 29, 30, 31, 32, 35, 37, 40, 41, 42, 43, 44, 46, 47, 47]
```

2026-11-27 22 → 2026-12-26 47（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `4b216040565e` · [字段定义](../../DATASET.md)*

# vfvincentwong2026/video-batch-id

⭐ 3 · TypeScript · MIT · 推送 2026-11-15 · [GitHub](https://github.com/vfvincentwong2026/video-batch-id) · 个人维护 · 中文 README

**给印尼短视频电商卖家：把参考素材批量生成可控二创变体**

面向 TikTok Indonesia / Shopee Video 卖家的参考素材二创执行体：VLM 解析参考视频拆成六维变量矩阵，运营勾选变量后批量生成变体；保真守卫（CLIP+颜色校验）与去重守卫（pHash+关键帧+音频指纹）拦截不合格变体。全部能力以 15 个 MCP 工具契约暴露（`POST /mcp`），花钱操作走两段式审批，A2A 仅提供只读委派；解析/生成/审核写入五层知识层，跑通配方可注册为 versioned Skill。依赖 Node 20+ 与 ffmpeg，生成需 OpenRouter key，不填则以 mock 模式运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个 MCP 工具契约（JSON-RPC），Web UI 只是其中一个客户端
- 双守卫：保真守卫 + 去重守卫，未过审不混入合格队列
- economy/standard 两档生成（veo-3.1-lite / wan-2.7），费用需审批确认
- A2A 只读委派，带 Agent Card 与 13 项对接断言

## 适用场景

- 把一条爆款视频批量产出过审的二创变体
- 管理 Master→变体的谱系树并沉淀可复用配方
- 通过 MCP 客户端或 A2A Agent 调用二创全流程

## 场景标签

`视频生成` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L34: Video Batch ID 把一条参考素材拆解成**可独立控制的变量矩阵**，让运营勾选「变什么、不变什么」，批量产出既保留核心、又足够不同的变体，并通过**保真守卫**和**去重守卫**确保每条都能用、都能过审。
> L42: - **MCP-first，AI-Native** — 所有能力先定义为 MCP 工具契约；Web UI 只是 MCP 的一个客户端；每次解析、生成、审核都在沉淀知识与 Skill，未来整体托管进 ai-native-dam。
> L66: - **保真守卫**：CLIP embedding + 颜色/通透度校验，确保变体里产品外观、品牌元素、核心卖点与 Master 一致。
> L168: |`economy`|`google/veo-3.1-lite`|4s|720p|无|**$0.12/条**|

## 星数曲线

```mermaid
xychart-beta
    title "vfvincentwong2026/video-batch-id 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-05"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-05 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `b83e24432947` · [字段定义](../../DATASET.md)*

# honestTai/auto-video-workflow

⭐ 3 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/honestTai/auto-video-workflow) · [官网](https://hrouter.net/) · 个人维护 · 中文 README

**给抖音创作者：AI 全自动口播视频生成与发布流水线**

面向抖音口播视频创作者的端到端自动化工作流：从创作者中心拉取 2s/5s 跳出率与完播数据做复盘，再执行搜证写稿、豆包语音逐字对齐配音、motion-lib 声明式动效编码、混音渲染、封面生成与抖音自动发布的 8 步闭环。v1 基于 HTML+motion-lib（60fps），v2 为 Remotion 开源底座（30fps 双画幅）；抖音部分以 MCP 工具（10 个）与 CLI 形式提供。运行依赖 Node.js 18+、FFmpeg 4.4+、Chrome、Python 3.10+ 及豆包语音 API Key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 步自治闭环：数据复盘→搜证→写稿→配音→渲染→封面→发布
- 从创作者中心拉取播放量、2s/5s 跳出率、完播率并自动诊断短板
- 配音先行：真实波形口型序列与逐字时间戳，渲染前逐幕校验时长
- douyin-video-mcp 提供 10 个 MCP 工具与同构 CLI

## 适用场景

- 批量自动生成口播讲解短视频并发布抖音
- 复盘自己账号的跳出率与完播数据，指导下期选题
- 把视频流水线挂载给 Claude Code / Codex 等 Agent 一句话出片

## 场景标签

`工作流自动化` `视频生成` · 领域:效率与自动化

## 证据(README 行号)

> L1: auto-video-workflow — 数据驱动的 AI 全自动口播视频生成与抖音发布流水线
> L22: **给 AI Agent 一句话主题，它自己做完一条 1080p / 60fps 的口播讲解视频并发到抖音。**
> L33: |**抖音 MCP**（`mcp/` `douyin-video-mcp`）|**10 个 MCP 工具 + 同构 CLI**|本机单账号凭证复用、**近期作品播放与 2s/5s 跳出率复盘**、**单作同级对比与流量来源诊断**

## 星数曲线

```mermaid
xychart-beta
    title "honestTai/auto-video-workflow 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-06 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `7730da345c37` · [字段定义](../../DATASET.md)*

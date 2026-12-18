# ChrisChen667788/wind-comic

⭐ 796 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ChrisChen667788/wind-comic) · [官网](https://github.com/ChrisChen667788/wind-comic) · 个人维护 · 中文 README

**一句话生成完整短剧的多 Agent AI 创作工作室**

基于 Next.js 的多 Agent AI 创作管线，用户输入一句话文本，产出剧本、角色设定、分镜、配音、时间线与 mp4 成片。核心机制是 Writer/Director/Producer 等 8 个专职 Agent 通过一致性契约交接，配合 LLM 网关（DeepSeek→MiniMax 自动回退）与 12+ 媒体引擎路由；提供实时多人协作时间线、导演级 3D 摆位控片台、逐帧检查与片段重拍、Vision-Audit 重试循环。采用 BYO LLM 模式，媒体引擎调用为付费 API；部分引擎集成在 README 中标注尚未经实际生成验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个专职 Agent 通过一致性契约交接的多 Agent 管线
- LLM 网关支持 DeepSeek→MiniMax 无代码修改回退
- 导演控片台：3D 摆位生成 staging 指令与 layout sketch
- 片段重拍与逐帧检查，全片时长与音频轨不变

## 适用场景

- 从一句话生成带配音与口型同步的竖屏短剧
- 多人实时协作编辑影片时间线
- 长篇小说自动分集改编为短剧系列
- 对单个镜头做框选重拍而不重新生成整段

## 场景标签

`多智能体` `视频生成` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L6:  Multi-agent AI studio · reusable characters · novel→season splitting · director's control room · real-time collab ·
> L59:  **System architecture** — five layers, top to bottom. The **Director** threads control across the seven pipeline a
> L44: It works because it doesn't try to be one giant model. It's an **honest multi-agent pipeline** where each role (Wri

## 星数曲线

```mermaid
xychart-beta
    title "ChrisChen667788/wind-comic 星数(近 23 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 708 --> 853
    line [720, 721, 722, 725, 726, 727, 728, 729, 740, 756, 762, 776, 790, 797, 811, 832, 835, 839, 840, 841, 794, 796, 796]
```

2026-11-19 720 → 2026-12-18 796（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2f8a6528af84` · [字段定义](../../DATASET.md)*

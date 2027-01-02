# dav-niu474/onetake

⭐ 15 · TypeScript · 推送 2026-12-25 · [GitHub](https://github.com/dav-niu474/onetake) · [官网](https://onetake-eno.pages.dev/) · 个人维护 · 中文 README

**给视频创作者的节点式 AI 视频生成画布，从提示词到成片**

基于 Next.js 16 + React Flow 的节点式画布应用，提供 14 种节点覆盖提示词输入、LLM 提示词扩写、CogView 文生图/图生图、文/图生视频、TTS 配音，以及服务端 ffmpeg 驱动的成片合成与视频拼接。通过 OpenAI 兼容协议接入自定义模型服务，未配置时回落内置智谱；内置 12 个场景模板与运行历史、素材库。云端版依赖 Cloudflare D1，成片合成节点暂不支持；本地运行需 bun 与系统 ffmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 种节点覆盖输入→AI 生成→编辑处理→输出全链路，类型化端口连线校验
- LLM 提示词扩写、CogView 文生图、文/图生视频、TTS 配音的真实执行管线
- 服务端 ffmpeg 实现成片合成与 5 种转场视频拼接
- 12 个内置模板一键载入完整创作链路

## 适用场景

- 从一段文案出发生成带配音的成片视频
- 把静态图片生成动态视频并拼接转场
- 用模板快速搭建短剧、MV、宣传片创作流

## 场景标签

`视频生成` `图像生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L8: **Node-based AI video creation canvas** — drag nodes, wire pipelines, and produce real AI-generated videos: prompt e
> L29: - **🤖 真实 AI 执行管线**（非模拟）：
> L126: > **AI 能力说明**：执行引擎通过 `z-ai-web-dev-sdk` 调用 LLM / 文生图 / 图生视频 / TTS 等模型服务，视频任务为云端异步生成（单段约 1-5 分钟，视质量档位而定）。

## 星数曲线

```mermaid
xychart-beta
    title "dav-niu474/onetake 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-23", "2026-12-26", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 16
    line [12, 13, 12, 13, 14, 15, 15]
```

2026-12-03 12 → 2027-01-02 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `dce988a2141b` · [字段定义](../../DATASET.md)*

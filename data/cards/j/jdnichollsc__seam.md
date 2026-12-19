# jdnichollsc/seam

⭐ 29 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/jdnichollsc/seam) · [官网](https://jdnichollsc.github.io/seam/) · 个人维护

**在本地 GPU 上用 LTX 模型生成首尾帧间 AI 视频转场**

基于 ComfyUI 与官方 Comfy SDK 的视频转场工具：输入两张图、两段片段或两个 .glb 模型，由 LTX-2.5 开放权重模型渲染首帧到尾帧之间的过渡（烟雾、水波、甩镜等 10 种经资格测试的效果）。提供 Web 工作台、CLI 与 MCP agent 插件三种入口，支持多镜头序列拼接、360° 环绕镜头、本地 Gemma-4 E2B 助手对话。每次生成存档完整 ComfyUI 工作流图可回放。无托管端点，渲染在本机 GPU 或 Comfy Cloud 上进行；要求 NVIDIA 32 GB 显存（24 GB 未测试）、64 GB 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LTX-2.5 首尾帧模型经 ComfyUI 核心节点本地渲染，效果经双图×双种子资格测试后才上架
- Web 工作台 / CLI / MCP 服务器共用同一后端，agent 可执行计划-渲染-审查-精修闭环
- 支持 .glb 3D 模型入镜（浏览器内取景与 120° 轨道录制）与多镜头序列编辑
- 每次生成导出精确工作流图，可在 ComfyUI 中重开检查

## 适用场景

- 为两段视频素材之间生成烟雾/水波等风格化转场
- 把多个镜头按顺序拼接成带转场的完整短片
- 通过 Claude Code 等 MCP agent 以指令方式批量生成与精修转场

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5:  Drop two images, two clips or two 3D models. Pick an effect. An open-weights video model renders the in-between
> L129: |Category fit|**Open Weights Only** by default: every render is LTX-2.5 (+ Gemma-4 E2B to read the shots) on your 
> L164: browser / CLI / agent (MCP)

## 星数曲线

```mermaid
xychart-beta
    title "jdnichollsc/seam 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-02", "2026-12-09", "2026-12-19"]
    y-axis "stars" 25 --> 30
    line [26, 27, 28, 29, 29]
```

2026-11-20 26 → 2026-12-19 29（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `065c972dfe4b` · [字段定义](../../DATASET.md)*

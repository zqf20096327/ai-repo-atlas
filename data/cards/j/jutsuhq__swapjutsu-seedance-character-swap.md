# jutsuhq/swapjutsu-seedance-character-swap

⭐ 19 · Swift · MIT · 推送 2026-11-23 · [GitHub](https://github.com/jutsuhq/swapjutsu-seedance-character-swap) · [官网](https://jutsustudio.com/swapjutsu/) · 组织维护

**Mac 上的开源视频角色替换应用：本地分析+云端渲染，无水印**

Swift 编写的 macOS 原生应用，输入 4–30 秒视频片段与每人一张图片，替换视频中的人物并保持动作与口型。分析阶段在 Mac 本地完成：Vision 人物分割、EdgeTAM（Core ML）跨镜头跟踪、Depth Anything V2 深度估计、本地 MLX 视觉模型（Qwen3-VL 8B 等）自动撰写提示词；渲染走 Seedance 2.5（Comfy 积分计费）或自有 ComfyUI 上的 Wan 2.2 Animate。内置 MCP 服务器供 Claude Code 等 agent 按每日预算调用。仅支持 macOS 15+ Apple Silicon，渲染需 Comfy 账户或自有 ComfyUI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地完成分割、跟踪、深度与提示词生成，仅渲染上云
- 渲染路由可选 Comfy 积分的 Seedance 2.5 或自有 GPU 上的 Wan 2.2 Animate
- 内置 MCP 服务器，带每日预算与权限限制的 agent 控制
- 模型经 SHA-256 校验下载，无账户无遥测

## 适用场景

- 替换短视频中的人物并保持原动作与口型
- 用自有 GPU 的 ComfyUI 免费渲染角色替换视频
- 通过 Claude Code 等 agent 批量驱动视频角色替换

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: **Swapjutsu is a free, open-source app to swap a character in a video on Mac, with no watermark.** It runs on
> L96: ||Step|On|What happens|Details|
> L134: The app ships an MCP server, so Claude Code or any MCP client can prepare and render for you:

## 星数曲线

```mermaid
xychart-beta
    title "jutsuhq/swapjutsu-seedance-character-swap 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 10 --> 20
    line [11, 12, 13, 14, 15, 16, 17, 19, 19]
```

2026-12-02 11 → 2027-01-01 19（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ef96b91afb42` · [字段定义](../../DATASET.md)*

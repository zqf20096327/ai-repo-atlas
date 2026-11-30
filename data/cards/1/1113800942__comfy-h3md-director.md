# 1113800942/comfy-h3md-director

⭐ 67 · Python · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/1113800942/comfy-h3md-director) · [官网](https://registry.comfy.org/nodes/comfyui-h3md-director) · 个人维护 · 中文 README

**ComfyUI 节点集：生成 2 分钟以上 1080p MiniMax H3 长视频**

为 ComfyUI 提供的 MiniMax H3 视频生成节点包：通过可视化 Director 规划分镜，以 Chained Context Windows（CCW）把续接镜头在同一时间线上渲染成无接缝长视频，单次运行可产出 2 分钟以上 1080p 内容。支持局部重绘（只重渲染出错几秒）、运动复制（参考视频驱动运动、照片决定外观）、多人替换、实时预览与 VRAM 自适应切分。安装方式为 git clone 到 custom_nodes 或 comfy-cli/ComfyUI-Manager。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CCW 链式上下文窗口实现无接缝长视频，硬切处保持干净
- 局部重绘：只重新渲染指定几秒，其余帧保持不变
- 运动复制：参考视频经 depth+SAM3+Fun ControlNet 驱动运动
- 按 VRAM 自动切分、磁盘缓存与断点续跑，可选 4B 文本编码器节省 10+ GB

## 适用场景

- 在 ComfyUI 里生成 2 分钟以上的 1080p 多镜头长视频
- 用真人视频的运动和口型替换为自己角色（多人换人）
- 对生成好的长视频只修复出错几秒而不整体重渲染
- 配合 Claude Code/Cursor 等 agent 用提示词技能撰写分镜 prompt

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Long, multi-shot MiniMax H3 video in ComfyUI — **2+ minutes at 1080p in one run**. Plan shots in a visual Director;
> L9: > H3MD does **not** include any MiniMax H3 weights; the model has its own license (see NOTICE.md).
> L27: - **Seamless long video (0.4.0, CCW)**: tick one switch on the Director and continued shots are rendered together o

## 星数曲线

```mermaid
xychart-beta
    title "1113800942/comfy-h3md-director 星数(近 17 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 3 --> 72
    line [8, 17, 20, 21, 23, 24, 26, 30, 31, 32, 33, 35, 55, 60, 62, 63, 67]
```

2026-11-02 8 → 2026-11-30 67（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `3608af4c8a5f` · [字段定义](../../DATASET.md)*

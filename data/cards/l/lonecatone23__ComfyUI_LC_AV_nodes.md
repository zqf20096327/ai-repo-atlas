# lonecatone23/ComfyUI_LC_AV_nodes

⭐ 23 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/lonecatone23/ComfyUI_LC_AV_nodes) · 个人维护

**为 ComfyUI 提供音频/视频节点的套件，含 MiniMax H3 工作流支持**

由 lonecatone23 维护的 ComfyUI 自定义节点包（v0.7.29，65 个节点），覆盖视频加载/保存/预览、`LC_AV_PIPE` 管线打包与编辑、音频剪辑/EQ/混音/响度归一/人声分离（Demucs）、音效生成（MMAudio）等。针对 MiniMax H3 提供 fit_to_model 帧率/长度匹配、taeh3 实时预览 VAE 下载与升采样节点；保存节点通过 ffmpeg 流式写盘控制内存并写入工作流元数据供 CivitAI 读取。依赖 ComfyUI 的 Python 环境（torch、numpy）、pyworld 与 imageio-ffmpeg。与图像节点包 LC123 为独立仓库，不可合并目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 65 个音频/视频节点，含 LC_AV_PIPE 管线打包/解包机制
- MiniMax H3 支持：fit_to_model 帧率长度匹配、taeh3 tiny VAE 自动下载、H3 升采样节点
- 视频保存经 ffmpeg 逐帧流式写入并带取消，长片段不占满内存
- 音频处理：Demucs 人声分离、3 段 EQ、LUFS 响度归一、混音 ducking

## 适用场景

- 在 ComfyUI 中用分镜+一致角色生成带配音与口型同步的 AI 影片
- 视频素材按目标模型（H3/Wan 2.2/LTX）的帧率与长度要求裁剪适配
- 对生成的视频做配乐混音、人声清理与响度归一
- 导出带提示词与工作流元数据的 mp4 并关联 CivitAI 模型页

## 场景标签

`视频生成` `语音合成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: Custom nodes for ComfyUI by lonecatone23.
> L9: * **Version:** 0.7.29 · **65 nodes**
> L30: **Requirements:** ComfyUI’s Python (`torch`, `numpy`), plus **pyworld** (LC Voice Shaper) and **imageio-ffmpeg** (a

## 星数曲线

```mermaid
xychart-beta
    title "lonecatone23/ComfyUI_LC_AV_nodes 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-12-26 23 → 2026-12-27 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `2402bf71a21e` · [字段定义](../../DATASET.md)*

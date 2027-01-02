# banzhangcaptain/ComfyUI-Banzhang-All

⭐ 303 · Python · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/banzhangcaptain/ComfyUI-Banzhang-All) · [官网](https://space.bilibili.com/15838129) · 个人维护 · 中文 README

**给 ComfyUI 用户的 MiniMax H3/MAGI-2 视频生成节点包**

面向 ComfyUI 的中文自定义节点包，围绕 MiniMax H3 与 MAGI-2 模型做视频生成：提供三段式采样流程（宣称 6GB 显存可跑高清视频）、多段无缝续接、Director Studio 与 AI Producer Hub 工作台、音频驱动与多图驱动一键 MV、多角色换脸、超分与插帧等节点。安装方式为放入 ComfyUI/custom_nodes 目录并重启；模型权重按 MiniMax H3 Community License 需另行获取，仓库本体采用 GPL-3.0-or-later，闭源集成需与作者另立协议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三段式采样工作流，支持 6GB 显存环境生成高清视频
- 多段无缝续接与音频驱动、多图驱动一键 MV 节点
- 多角色换脸（SAM3 跟踪）与超分、插帧工具集
- 内置 MAGI-2 纯推理引擎与自适应显存/内存规划（16G–128G RAM 配置文件）

## 适用场景

- 在低显存消费级 GPU 上跑 H3 高清视频生成流程
- 用多段续接制作长视频或短剧成片
- 音频驱动生成分镜 MV 并做换脸、超分、插帧后期

## 场景标签

`视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: A Chinese-language ComfyUI custom node pack for video generation with the MiniMax H3 model. Built around the "three-
> L7: Includes multi-segment continuation, Director Studio, the AI Producer Hub, pin-frame drift control, VRAM management,
> L91: - New: **MAGI-2 Studio** — all-in-one audio/video engine with adaptive GPU/VRAM scheduling, text/image/audio-guided

## 星数曲线

```mermaid
xychart-beta
    title "banzhangcaptain/ComfyUI-Banzhang-All 星数(近 9 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 237 --> 303
    line [242, 275, 283, 284, 287, 289, 295, 298, 298]
```

2026-12-23 242 → 2027-01-02 298（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `1fc1246419ce` · [字段定义](../../DATASET.md)*

# Rimagination/h3lite

⭐ 556 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Rimagination/h3lite) · 个人维护 · 中文 README

**用 MiniMax H3 和 ComfyUI 在本机生成有声视频的 Codex 技能集**

一组供 AI 助手（Codex/Claude Code/Qoder/MCP 客户端）调用的本地视频生成技能：助手读取提示词或首帧图后，先检查显卡与模型空间，再驱动本机 ComfyUI 出片，支持文生视频、图生视频、首尾帧与参考素材四条路线，音轨随画面一同生成。围绕短片制作提供分镜拆解、逐镜排队生成、自动验收与剪辑的六个 Skill，另附浏览器版本地工作台管理项目与选片。限定 Windows + NVIDIA，模型经百度网盘分发，Apple Silicon 仅指向社区 MLX 实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- T2VA/I2VA/FL2VA/Ref2VA 四条生成路线，音轨随画面生成
- 按 8 GB/16 GB 显存提供 Set A/B/C 组件集与加速配置
- h3-director→h3-generate→h3-post 的逐镜短片工作流，支持中断续跑
- Blender 白模预演与 ShotSpec 多机位 previz 接入生成流程

## 适用场景

- 在没有公网 API 的本机用 ComfyUI 生成带声音的短视频
- 把一段故事自动拆成多个镜头并逐镜生成、验收、剪成短片
- 用 Blender 白模预演运镜后作为参考生成成片

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L9: **用 MiniMax H3 和 ComfyUI 在本机生成有声视频。** 给 AI 助手一段描述或一张首帧图，先检查显卡和模型所需空间，再试做五秒样片。制作多镜头短片时，可以继续拆分镜头、预演运镜和比较不同版本。
> L42: |**标准 MCP 客户端**|用 Node.js 启动随仓库提供的 MCP 服务，指向本机 ComfyUI。启动与配置|
> L95: |**8 GB 显存**。在带 32 GB 内存的 RTX 4070 Laptop 上验证|**Set A** · 低显存|百度网盘 · `4hri`|

## 星数曲线

```mermaid
xychart-beta
    title "Rimagination/h3lite 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 546 --> 557
    line [547, 552, 555, 556, 556]
```

2026-12-21 547 → 2027-01-02 556（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `feb496ac1f10` · [字段定义](../../DATASET.md)*

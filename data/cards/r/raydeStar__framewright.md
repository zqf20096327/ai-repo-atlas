# raydeStar/framewright

⭐ 16 · C# · MIT · 推送 2026-12-29 · [GitHub](https://github.com/raydeStar/framewright) · [官网](https://github.com/raydeStar/framewright/releases/latest) · 个人维护

**给导演和小团队的本地优先分镜与电影前期制作工作台**

面向导演、编剧和小团队的分镜与前期制作软件：用户描述镜头后，工具将角色、摄像机、参考图、每个版本与审批结果集中管理。核心流程包括草图起稿、3D 场景排布（Blender 配套）、版本对比与标注审批、按序剪辑并导出 MP4。AI 功能默认关闭，需用户自行启用；ComfyUI 用于本地生图/生视频，Codex 可云端生图，AI agent 仅能建议、无审批权限。仅支持 Windows 10/11，0.1.0 为首个版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 镜头板管理整个序列，每个版本可对比、标注、审批且不被覆盖
- Director Mode 中 AI agent 查看当前画面并建议修改，由用户决定是否应用
- 本地生图需 ComfyUI 约 49GB 模型文件，生视频需 MiniMax H3 约 39GB
- 不连接任何服务即可完成规划、草图与审批

## 适用场景

- 开拍前逐镜规划并预览镜头顺序
- 对比同一镜头的多个生成版本并审批定稿
- 在本地用 ComfyUI 生成预览画面与视频
- 把草图排布成 3D 场景并渲染静帧或动态镜头

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L21: Framewright is storyboarding and pre-production software for directors, writers, and small teams. You describe a sh
> L59: 3. **Look around** the sample project, or start your own from the project menu. You don't need to connect anything 
> L124: **Do I have to use an AI agent?** No. Everything an agent can help with also works by hand.

## 星数曲线

```mermaid
xychart-beta
    title "raydeStar/framewright 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-31", "2027-01-02"]
    y-axis "stars" 10 --> 16
    line [11, 12, 13, 14, 15, 15]
```

2026-12-10 11 → 2027-01-02 15（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e598764f22af` · [字段定义](../../DATASET.md)*

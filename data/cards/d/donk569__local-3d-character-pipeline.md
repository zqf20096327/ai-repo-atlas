# donk569/local-3d-character-pipeline

⭐ 19 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/donk569/local-3d-character-pipeline) · [官网](https://github.com/donk569/local-3d-character-pipeline/releases/latest) · 个人维护 · 中文 README

**面向 Windows 用户的全本地 3D 角色生成流水线，五步出走路动画 GLB**

串联 ComfyUI(Flux GGUF)、混元3D 与 Blender 的本地流水线：提示词生图 → 图生 3D 模型 → 测体型并自动绑骨 → 走路动画 → 减面导出 GLB，每步在网页界面人工确认后进入下一步，任务状态落盘可恢复。仅支持 Windows 10/11，README 给出 RTX 4060 8GB 的实测耗时，并预留 50GB 磁盘。上色采用顶点色投影，串色/错位问题使其默认关闭，成品贴图需自行用 Blender/Substance 处理；FLUX.1 [dev] 与混元3D 权重许可限制商用。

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

- 五阶段流水线（生图→图生3D→绑骨→动画→导出），每步人工确认，支持重跑/重试
- 自动体型判定：人形绑骨，四足/黏连体型跳过只出静态模型
- FastAPI 后端 + 单页前端，任务状态落盘，服务重启恢复
- 导出含减面（默认 8 万面）与清单 JSON

## 适用场景

- 从一句中文提示词生成带走路动画的白模角色 GLB
- 照片/三视图转 3D 模型并自动绑骨
- 为 Blender 后续贴图工作流提供白模与自动减面导出

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: ComfyUI(Flux) 生图 → 混元3D 出模型 → Blender 绑骨 → 走路动画 → 顶点色/GLB。全本地，五步人工确认。Windows 10/11，RTX 4060 8GB 实测可跑。
> L51: |① 生图|Flux GGUF，中文自动翻译；可选三视图转面图自动切分|`01_image.png`|
> L97: app.py                 FastAPI 五阶段调度

## 星数曲线

```mermaid
xychart-beta
    title "donk569/local-3d-character-pipeline 星数(近 9 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-29"]
    y-axis "stars" 3 --> 20
    line [4, 6, 11, 13, 16, 17, 18, 19, 19]
```

2026-12-16 4 → 2026-12-29 19（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `a95bd5454801` · [字段定义](../../DATASET.md)*
